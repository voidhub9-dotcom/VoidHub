

-- VoidHub Key System (fixed build)
-- The old file was only `return function(...) ... end`, so executing it built a
-- function and threw it away: no UI, no errors. It now runs itself.

local function VoidHubKeySystem(...)
if not game:IsLoaded() then
	local waited = 0
	while not game:IsLoaded() and waited < 15 do
		task.wait(0.2)
		waited = waited + 0.2
	end
end

local CONFIG = {
	LootLabsLink = "https://flowauth.net/reward/647035931b7937d31d2c841c29b48894",
	PremiumLink = "https://voidhub.sellhub.cx",
	DiscordLink = "https://discord.gg/voidhu",
	WebsiteLink = "https://www.voidon.top",
	SaveFile = "VoidHub/key.txt",
	AssetFolder = "VoidHub/assets",
	AssetBase = "https://pastevoid.lovable.app/pack/oMf8Azh2aJ/",
	LoaderUrl = "https://flowauth.net/v1/loaders/647035931b7937d31d2c841c29b48894.lua",
	ValidateKey = nil,
	OnUnlocked = nil,

	ReadyMarkers = { "VoidHubReady", "VoidHubLoaded" },
	ReadyTimeout = 30,

	HwidResetCooldownHours = 24,
}

local ASSETS = {
	"logo", "glow", "shadow",
	"icon_key", "icon_paste", "icon_arrow", "icon_close", "icon_external",
	"icon_crown", "icon_chat", "icon_globe", "icon_check", "icon_alert",
}

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera or workspace:WaitForChild("Camera", 10)
local env = (getgenv and getgenv()) or _G

local function fs(name)
	local f = env[name]
	if f == nil and getfenv then f = getfenv(0)[name] end
	return type(f) == "function" and f or nil
end
local function try(f, ...)
	local ok, r = pcall(f, ...)
	if ok then return r end
end

local hasFs = fs("writefile") ~= nil and fs("readfile") ~= nil and fs("isfile") ~= nil
local getAsset = fs("getcustomasset") or fs("getsynasset")
local setClip = fs("setclipboard") or fs("toclipboard")
local getClip = fs("getclipboard")

local ROBLOX_UA = "Roblox/WinInet"

local function isBlockStub(body)
	if type(body) ~= "string" or #body > 600 then return false end
	return body:find("FlowAuth", 1, true) ~= nil and body:find("automated source fetching", 1, true) ~= nil
end

local function httpGet(url, opts)
	opts = opts or {}
	local ua = opts.userAgent or ROBLOX_UA

	local req = fs("request") or fs("http_request") or (syn and syn.request)
	if req then
		local r = try(req, {
			Url = url, Method = "GET",
			Headers = { ["User-Agent"] = ua, ["Accept"] = "*/*" },
		})
		if r and (r.StatusCode == nil or r.StatusCode < 400) and type(r.Body) == "string" and #r.Body > 0 then
			return r.Body
		end
	end

	local body = try(function() return game:HttpGet(url, true) end)
	if type(body) == "string" and #body > 0 and not isBlockStub(body) then return body end
	return nil
end

local ERROR_CODES = {}

local CAPTURE = {}

local function recordCodes(line)
	local found = false
	local code
	for c in line:gmatch("%[FlowAuthError:([%w_]+)%]") do
		code, found = c:lower(), true
		ERROR_CODES[#ERROR_CODES + 1] = code
	end
	if not found then

		code = line:match("FlowAuthError:%s*([%w_]+)")
		if code then
			ERROR_CODES[#ERROR_CODES + 1] = code:lower()
		end
	end
end

local function captureOutput(...)
	local parts = {}
	for i = 1, select("#", ...) do
		parts[i] = tostring((select(i, ...)))
	end
	local line = table.concat(parts, " ")
	recordCodes(line)
	local low = line:lower()
	if low:find("flowauth", 1, true) then
		local safeLine = "FlowAuth"
		if low:find("linked to another device", 1, true) or low:find("hwid", 1, true) or low:find("device mismatch", 1, true) then
			safeLine = "FlowAuth hwid"
		elseif low:find("expir") or low:find("inactive") then
			safeLine = "FlowAuth expired"
		elseif low:find("blacklist") or low:find("banned") then
			safeLine = "FlowAuth blacklist"
		elseif low:find("rate limit") or low:find("cooldown") or low:find("too many") then
			safeLine = "FlowAuth rate limit"
		elseif low:find("invalid") or low:find("not found") or low:find("wrong") or low:find("unauthorized") or low:find("deleted") or low:find("does not exist") or low:find("revoked") or low:find("suspended") then
			safeLine = "FlowAuth invalid"
		end
		CAPTURE[#CAPTURE + 1] = safeLine
		return true
	end
	CAPTURE[#CAPTURE + 1] = line
	return false
end

local function hookOutputs()
	local targets = { env }
	if _G and _G ~= env then targets[#targets + 1] = _G end
	local saved = {}
	for _, t in ipairs(targets) do
		for _, name in ipairs({ "print", "warn" }) do
			local orig = t[name]
			if type(orig) == "function" then
				local hooked = pcall(function()
					t[name] = function(...)
						local flowAuthMessage = captureOutput(...)
						if flowAuthMessage then return end
						return orig(...)
					end
				end)
				if hooked then saved[#saved + 1] = { t, name, orig } end
			end
		end
	end
	return saved
end

local function unhookOutputs(saved)
	for i = #saved, 1, -1 do
		local rec = saved[i]
		pcall(function() rec[1][rec[2]] = rec[3] end)
	end
end

local ERROR_INFO = {
	invalid_key = { kind = "INVALID", msg = "That key isn't valid. Check for typos or grab a new one." },
	premium_required = { kind = "INVALID", msg = "This key doesn't unlock VoidHub. Use a project key." },
	key_expired = { kind = "EXPIRED", msg = "Your key has expired. Get a fresh one." },
	key_paused = { kind = "PAUSED", msg = "This key is paused by the seller. Ask in Discord." },
	key_revoked = { kind = "REVOKED", msg = "This key was revoked. Get a fresh one." },
	hwid_mismatch = { kind = "HWID", msg = "This key is locked to another device. Reset it (once per 24h) or get a new key." },
	blacklisted = { kind = "BLACKLIST", msg = "This device is blocked from VoidHub." },
	no_script_for_game = { kind = "GAME", msg = "VoidHub doesn't run in this game." },
	script_disabled = { kind = "DISABLED", msg = "VoidHub is temporarily disabled. Try again later." },
	instance_limit_reached = { kind = "INSTANCE", msg = "This key is already running elsewhere. Close it, then retry." },
	incompatible_executor = { kind = "EXECUTOR", msg = "Your executor isn't supported. Switch executor and retry." },
	rate_limited = { kind = "RATE", msg = "Too many attempts. Wait a minute, then retry." },
	payload_too_large = { kind = "LOADER", msg = "The loader payload failed to download. Retry." },
	payload_unavailable = { kind = "LOADER", msg = "The loader payload is unavailable right now. Retry shortly." },
	runtime_outdated = { kind = "OUTDATED", msg = "Your executor's runtime is too old. Update it." },
	nonce_reused = { kind = "SECURITY", msg = "Handshake failed. Rejoin the game and retry." },
	challenge_rejected = { kind = "SECURITY", msg = "Handshake was rejected. Rejoin the game and retry." },
	launch_ticket_rejected = { kind = "SECURITY", msg = "Launch ticket was rejected. Rejoin the game and retry." },
	server_busy = { kind = "SERVER", msg = "FlowAuth is busy. Try again in a moment." },
	database_unavailable = { kind = "SERVER", msg = "FlowAuth is unreachable. Try again in a moment." },
	internal_error = { kind = "SERVER", msg = "FlowAuth hit an internal error. Try again shortly." },
	loader_unavailable = { kind = "LOADER", msg = "Couldn't download the loader. Check your connection and retry." },
	loader_blocked = { kind = "LOADER", msg = "FlowAuth refused the loader download. Update your executor or retry." },
	loadstring_missing = { kind = "EXECUTOR", msg = "loadstring is unavailable in this executor. Switch executor and retry." },
	loader_parse = { kind = "LOADER", msg = "The loader couldn't be parsed. Retry, or update your executor." },
}

local function latestCode()
	return ERROR_CODES[#ERROR_CODES] or nil
end

local ERROR_WORDS = {
	"invalid", "expir", "inactive", "hwid", "device", "blacklist", "banned",
	"unauthor", "not found", "deleted", "does not exist", "rate limit",
	"cooldown", "too many", "revoked", "suspended", "paused", "instance",
}

local function capturedError()
	for _, line in ipairs(CAPTURE) do
		local low = line:lower()
		if low:find("flowauth", 1, true) then
			for _, word in ipairs(ERROR_WORDS) do
				if low:find(word, 1, true) then return line end
			end
		end
	end
	return nil
end

local function envTables()
	if _G and _G ~= env then return { env, _G } end
	return { env }
end

local function readReadyMarker()
	for _, t in ipairs(envTables()) do
		for _, name in ipairs(CONFIG.ReadyMarkers) do
			if t[name] then return name end
		end
	end
	return nil
end

local function clearReadyMarker()
	for _, t in ipairs(envTables()) do
		for _, name in ipairs(CONFIG.ReadyMarkers) do
			pcall(function() t[name] = nil end)
		end
	end
end

local FONT = "rbxasset://fonts/families/GothamSSm.json"
local function font(w) return Font.new(FONT, w or Enum.FontWeight.Regular) end

local WHITE = Color3.new(1, 1, 1)
local C = {
	Card = Color3.fromRGB(11, 11, 11),
	Field = Color3.fromRGB(21, 21, 21),
	Sub = Color3.fromRGB(163, 163, 163),
	Muted = Color3.fromRGB(122, 122, 122),
	Faint = Color3.fromRGB(107, 107, 107),
	Link = Color3.fromRGB(189, 189, 189),
	Green = Color3.fromRGB(52, 211, 153),
	Red = Color3.fromRGB(248, 113, 113),
	Amber = Color3.fromRGB(251, 191, 36),
	GoldA = Color3.fromRGB(247, 220, 134),
	GoldB = Color3.fromRGB(221, 174, 64),
	GoldText = Color3.fromRGB(35, 26, 4),
	GoldSub = Color3.fromRGB(90, 69, 16),
}

local function new(class, props, children)
	local inst = Instance.new(class)
	local parent
	for k, v in pairs(props or {}) do
		if k == "Parent" then parent = v else inst[k] = v end
	end
	for _, c in ipairs(children or {}) do c.Parent = inst end
	if parent then inst.Parent = parent end
	return inst
end
local function corner(r) return new("UICorner", { CornerRadius = UDim.new(0, r) }) end
local function stroke(color, tr, th)
	return new("UIStroke", { Color = color, Transparency = tr, Thickness = th or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border })
end
local function pad(t, r, b, l)
	return new("UIPadding", { PaddingTop = UDim.new(0, t), PaddingRight = UDim.new(0, r), PaddingBottom = UDim.new(0, b), PaddingLeft = UDim.new(0, l) })
end
local function list(dir, gap, h, v)
	return new("UIListLayout", {
		FillDirection = dir, Padding = UDim.new(0, gap or 0), SortOrder = Enum.SortOrder.LayoutOrder,
		HorizontalAlignment = h or Enum.HorizontalAlignment.Left, VerticalAlignment = v or Enum.VerticalAlignment.Top,
	})
end
local function text(props)
	props.BackgroundTransparency = 1
	props.TextColor3 = props.TextColor3 or WHITE
	props.FontFace = props.FontFace or font()
	props.TextXAlignment = props.TextXAlignment or Enum.TextXAlignment.Left
	props.AutomaticSize = props.AutomaticSize or Enum.AutomaticSize.XY
	return new("TextLabel", props)
end
local function tween(obj, t, goal)
	local tw = TweenService:Create(obj, TweenInfo.new(t, Enum.EasingStyle.Quint, Enum.EasingDirection.Out), goal)
	tw:Play()
	return tw
end
local function hover(btn, target, normal, over)
	btn.MouseEnter:Connect(function() tween(target, 0.15, over) end)
	btn.MouseLeave:Connect(function() tween(target, 0.2, normal) end)
end

local function pressFx(btn, amount)
	local scale = btn:FindFirstChildOfClass("UIScale") or new("UIScale", { Parent = btn, Scale = 1 })
	btn.MouseButton1Down:Connect(function() tween(scale, 0.08, { Scale = amount or 0.97 }) end)
	local function release() tween(scale, 0.2, { Scale = 1 }) end
	btn.MouseButton1Up:Connect(release)
	btn.MouseLeave:Connect(release)
	return scale
end

local function fadeTargets(root)
	local out = {}
	for _, d in ipairs(root:GetDescendants()) do
		if d:IsA("TextLabel") or d:IsA("TextButton") or d:IsA("TextBox") then
			out[#out + 1] = { d, "TextTransparency", d.TextTransparency }
			if d:IsA("TextButton") then out[#out + 1] = { d, "BackgroundTransparency", d.BackgroundTransparency } end
		elseif d:IsA("ImageLabel") or d:IsA("ImageButton") then
			out[#out + 1] = { d, "ImageTransparency", d.ImageTransparency }
		elseif d:IsA("Frame") then
			out[#out + 1] = { d, "BackgroundTransparency", d.BackgroundTransparency }
		elseif d:IsA("UIStroke") then
			out[#out + 1] = { d, "Transparency", d.Transparency }
		end
	end
	return out
end

local function fadeIn(root, delay, duration)
	local list = fadeTargets(root)
	for _, rec in ipairs(list) do
		pcall(function() rec[1][rec[2]] = 1 end)
	end
	task.delay(delay or 0, function()
		for _, rec in ipairs(list) do
			if rec[1].Parent then
				pcall(function() rec[1][rec[2]] = 1 end)
				tween(rec[1], duration or 0.35, { [rec[2]] = rec[3] })
			end
		end
	end)
end

local function popIn(obj, delay, from)
	local scale = obj:FindFirstChildOfClass("UIScale") or new("UIScale", { Parent = obj, Scale = 1 })
	scale.Scale = from or 0.9
	task.delay(delay or 0, function() tween(scale, 0.42, { Scale = 1 }) end)
	return scale
end

local function shake(obj, degrees, passes)
	degrees = degrees or 2
	passes = passes or 3
	task.spawn(function()
		for _ = 1, passes do
			tween(obj, 0.06, { Rotation = degrees })
			task.wait(0.07)
			tween(obj, 0.06, { Rotation = -degrees })
			task.wait(0.07)
		end
		tween(obj, 0.1, { Rotation = 0 })
	end)
end

local function loopTween(obj, prop, a, b, period, stopFn)
	task.spawn(function()
		while not (stopFn and stopFn()) do
			tween(obj, period, { [prop] = b })
			task.wait(period)
			if stopFn and stopFn() then break end
			tween(obj, period, { [prop] = a })
			task.wait(period)
		end
	end)
end

local function ensureFolder(path)
	if not (makefolder and isfolder) then return end
	local acc = ""
	for part in path:gmatch("[^/]+") do
		acc = acc == "" and part or (acc .. "/" .. part)
		if not isfolder(acc) then pcall(makefolder, acc) end
	end
end

local Images = {}
local function loadAssets()
	if not (hasFs and getAsset) then return end
	ensureFolder(CONFIG.AssetFolder)
	local pending = #ASSETS
	for _, name in ipairs(ASSETS) do
		task.spawn(function()
			local path = CONFIG.AssetFolder .. "/" .. name .. ".png"
			local ok = pcall(function()
				if not isfile(path) then
					local data = httpGet(CONFIG.AssetBase .. name .. ".png")
					if type(data) ~= "string" or data:sub(2, 4) ~= "PNG" then error("bad png") end
					writefile(path, data)
				end
			end)
			if ok then
				local okA, id = pcall(getAsset, path)
				if okA and id then Images[name] = id end
			end
			pending = pending - 1
		end)
	end
	local t0 = os.clock()
	while pending > 0 and os.clock() - t0 < 8 do task.wait() end
end

local function icon(parent, name, size, color, props)
	local img = new("ImageLabel", {
		Name = name, Parent = parent, BackgroundTransparency = 1, Size = UDim2.fromOffset(size, size),
		Image = Images[name] or "", ImageColor3 = color or WHITE, ScaleType = Enum.ScaleType.Fit,
	})
	for k, v in pairs(props or {}) do img[k] = v end
	img.Visible = Images[name] ~= nil
	return img
end

local function readSavedKey()
	if not hasFs then return nil end
	local ok, data = pcall(function() return isfile(CONFIG.SaveFile) and readfile(CONFIG.SaveFile) end)
	if ok and type(data) == "string" and #data > 0 then return (data:gsub("%s+", "")) end
	return nil
end

local function clipboardKey()
	if not getClip then return nil end
	local ok, raw = pcall(getClip)
	if not ok or type(raw) ~= "string" then return nil end
	raw = raw:gsub("^%s+", ""):gsub("%s+$", "")
	local inline = raw:match('%)%s*%(%s*"([^"]+)"%s*%)%s*$')
	if inline then raw = inline end
	local v = raw:gsub("%s+", "")
	if #v < 8 or #v > 160 then return nil end
	if not v:match("^[%w%-_]+$") then return nil end
	return v
end
local function normalizeKey(value)
	if type(value) ~= "string" then return nil end
	local key = value:gsub("%s+", "")
	return key ~= "" and key or nil
end
local suppliedKey = normalizeKey((...))
local initialKey = suppliedKey
local function saveKey(key)
	if not hasFs then return end
	ensureFolder(CONFIG.SaveFile:match("^(.*)/[^/]+$") or "")
	pcall(writefile, CONFIG.SaveFile, key)
end
local function clearSavedKey()
	if hasFs and delfile then pcall(function() if isfile(CONFIG.SaveFile) then delfile(CONFIG.SaveFile) end end) end
end

local function describeError(err)
	local raw = tostring(err or "")
	local code = raw:match("%[FlowAuthError:([%w_]+)%]") or raw:match("FlowAuthError:%s*([%w_]+)")
	code = code and code:lower()
	local info = code and ERROR_INFO[code]
	if info then return info.msg, info.kind, code end

	local m = raw:lower()
	if m:match("^http_5%d%d") or m:find("server error") then
		return "FlowAuth is having trouble. Try again shortly.", "SERVER", code
	elseif m:find("linked to another device") or m:find("hwid") or m:find("device mismatch") then
		return ERROR_INFO.hwid_mismatch.msg, "HWID", "hwid_mismatch"
	elseif m:find("expir") or m:find("inactive") then
		return ERROR_INFO.key_expired.msg, "EXPIRED", "key_expired"
	elseif m:find("pause") then
		return ERROR_INFO.key_paused.msg, "PAUSED", "key_paused"
	elseif m:find("blacklist") or m:find("banned") or m:find("blocked") then
		return ERROR_INFO.blacklisted.msg, "BLACKLIST", "blacklisted"
	elseif m:find("rate") or m:find("cooldown") or m:find("too many") then
		return ERROR_INFO.rate_limited.msg, "RATE", "rate_limited"
	elseif m:find("instance") then
		return ERROR_INFO.instance_limit_reached.msg, "INSTANCE", "instance_limit_reached"
	elseif m:find("executor") then
		return ERROR_INFO.incompatible_executor.msg, "EXECUTOR", "incompatible_executor"
	elseif m:find("without starting") then
		return "That key didn't start VoidHub. It's invalid, used up, or expired.", "INVALID", "no_start"
	elseif m:find("invalid") or m:find("not found") or m:find("wrong") or m:find("unauthor") then
		return ERROR_INFO.invalid_key.msg, "INVALID", "invalid_key"
	end
	return "Key check failed. Please try again.", "UNKNOWN", code
end

local function keyMeta()
	local meta = {}
	for _, t in ipairs(envTables()) do
		if t.LRM_SecondsLeft ~= nil then meta.secondsLeft = tonumber(t.LRM_SecondsLeft) end
		if t.LRM_KeyTier ~= nil then meta.tier = tostring(t.LRM_KeyTier) end
		if t.LRM_TotalExecutions ~= nil then meta.executions = tonumber(t.LRM_TotalExecutions) end
		if t.LRM_UserNote ~= nil then meta.note = tostring(t.LRM_UserNote) end
	end
	return meta
end

local function formatLeft(seconds)
	if not seconds then return nil end
	if seconds < 0 then return "no expiry" end
	local mins = math.floor(seconds / 60)
	local hours = math.floor(mins / 60)
	local days = math.floor(hours / 24)
	if days > 0 then return string.format("%dd %dh left", days, hours % 24) end
	if hours > 0 then return string.format("%dh %dm left", hours, mins % 60) end
	return string.format("%dm left", mins)
end

local function runLoader(key)
	if CONFIG.LoaderUrl == "" then return false, "Loader URL is not set yet" end
	key = tostring(key or ""):gsub("%s+", "")
	if key == "" then return false, "No key entered" end

	clearReadyMarker()
	CAPTURE = {}
	ERROR_CODES = {}
	local savedHooks = hookOutputs()

	local done, ok, err = false, false, nil

	task.spawn(function()
		local body
		for attempt = 1, 2 do
			body = httpGet(CONFIG.LoaderUrl)
			if type(body) == "string" and #body > 16 then break end
			task.wait(0.4 * attempt)
		end
		if type(body) ~= "string" or #body < 16 then
			ok, err, done = false, "[FlowAuthError:loader_unavailable]", true
			return
		end
		if isBlockStub(body) then
			ok, err, done = false, "[FlowAuthError:loader_blocked]", true
			return
		end
		local ls = fs("loadstring") or loadstring
		if not ls then
			ok, err, done = false, "[FlowAuthError:loadstring_missing]", true
			return
		end
		local fn, perr = ls(body)
		if type(fn) ~= "function" then
			ok, err, done = false, "[FlowAuthError:loader_parse]", true
			return
		end
		ok, err = pcall(fn, key)
		done = true
	end)

	local started = os.clock()
	while os.clock() - started < CONFIG.ReadyTimeout do
		if readReadyMarker() then break end
		if done then break end
		task.wait(0.1)
	end

	local ready = readReadyMarker()
	unhookOutputs(savedHooks)

	if ready then
		return true, nil, keyMeta()
	end

	local code = latestCode()
	local captured = capturedError()
	local message, kind = describeError(code and ("[FlowAuthError:" .. code .. "]") or (captured or err or ""))
	if code or captured then
		return false, message, { kind = kind, code = code }
	end

	if done then
		if ok then
			return false,
				"The loader finished without starting VoidHub. That usually means the key was rejected.",
				{ kind = "INVALID", code = "no_start" }
		end
		return false, tostring(err or "Loader failed"), { kind = "UNKNOWN" }
	end


	return false,
		"VoidHub is taking longer than usual to start. Give it a few seconds, then retry.",
		{ kind = "TIMEOUT" }
end

local function checkKey(key)
	if type(CONFIG.ValidateKey) == "function" then
		local ok, valid, msg = pcall(CONFIG.ValidateKey, key)
		if not ok then return false, "UNKNOWN", "Key check failed. Please try again." end
		if valid == true then return true end
		local text, kind, code = describeError(msg or "invalid")
		return false, kind, text, { kind = kind, code = code }
	end
	local ok, err, meta = runLoader(key)
	if ok then return true, nil, nil, meta end
	local text, kind = describeError(err)
	if meta and meta.kind and kind == "UNKNOWN" then kind = meta.kind end
	return false, kind, text, meta
end

local function afterValidate(key)
	if type(CONFIG.ValidateKey) == "function" then
		if type(CONFIG.OnUnlocked) == "function" then
			local ok, err = pcall(CONFIG.OnUnlocked, key)
			if not ok then warn("[VoidHub] OnUnlocked callback failed") end
		elseif CONFIG.LoaderUrl ~= "" then
			runLoader(key)
		end
	end
end

if env.VoidHubKeyUI and env.VoidHubKeyUI.Parent then env.VoidHubKeyUI:Destroy() end

loadAssets()

local guiParent
do
	local ok, hui = pcall(function() return gethui and gethui() end)
	if ok and hui then
		guiParent = hui
	else
		local okC, core = pcall(function() return game:GetService("CoreGui") end)
		guiParent = (okC and core) or LocalPlayer:WaitForChild("PlayerGui")
	end
end

local Gui = new("ScreenGui", {
	Name = "VoidHubKeySystem", IgnoreGuiInset = true, ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999,
})
if syn and syn.protect_gui then pcall(syn.protect_gui, Gui) end
local placed = pcall(function() Gui.Parent = guiParent end)
if not placed or not Gui.Parent then
	pcall(function() Gui.Parent = LocalPlayer:WaitForChild("PlayerGui", 5) end)
end
if not Gui.Parent then
	warn("[VoidHub] Could not attach the key UI to any GUI container.")
	print("[VoidHub] Could not attach the key UI to any GUI container.")
	Gui:Destroy()
	return
end
env.VoidHubKeyUI = Gui

local Dim = new("Frame", {
	Name = "Dim", Parent = Gui, Size = UDim2.fromScale(1, 1),
	BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1, BorderSizePixel = 0,
})

local CARD_W = 520
local Holder = new("Frame", {
	Name = "Holder", Parent = Gui, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(CARD_W, 600), BackgroundTransparency = 1,
})
local Scale = new("UIScale", { Parent = Holder, Scale = 1 })

local Shadow = new("ImageLabel", {
	Name = "Shadow", Parent = Holder, ZIndex = 0, BackgroundTransparency = 1,
	AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 18),
	Size = UDim2.new(1, 90, 1, 90), Image = Images.shadow or "", ImageTransparency = 0.35,
	ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(96, 96, 160, 160),
})

local Card = new("Frame", {
	Name = "Card", Parent = Holder, ZIndex = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundColor3 = C.Card, BorderSizePixel = 0, ClipsDescendants = true,
}, { corner(28), stroke(WHITE, 0.9) })

local Glow = new("ImageLabel", {
	Name = "Glow", Parent = Card, ZIndex = 1, BackgroundTransparency = 1,
	AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0, 70),
	Size = UDim2.fromOffset(460, 400), Image = Images.glow or "", ImageTransparency = 0.82,
})

local CardScale = new("UIScale", { Parent = Card, Scale = 1 })

local Body = new("Frame", {
	Name = "Body", Parent = Card, ZIndex = 2, BackgroundTransparency = 1,
	Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
}, { list(Enum.FillDirection.Vertical, 0, Enum.HorizontalAlignment.Center) })

local function syncHolder()
	local s = Scale.Scale
	if s > 0 then Holder.Size = UDim2.fromOffset(CARD_W, Card.AbsoluteSize.Y / s) end
end
local function updateScale()
	local vp = (Camera and Camera.ViewportSize) or Vector2.new(1280, 720)
	local h = math.max(Card.AbsoluteSize.Y / math.max(Scale.Scale, 0.01), 560)
	Scale.Scale = math.clamp(math.min(vp.X * 0.9 / CARD_W, vp.Y * 0.9 / h), 0.45, 1)
	syncHolder()
end

local Hero = new("Frame", {
	Name = "Hero", Parent = Body, LayoutOrder = 1, BackgroundTransparency = 1,
	Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
}, { pad(40, 0, 28, 0), list(Enum.FillDirection.Vertical, 14, Enum.HorizontalAlignment.Center) })

local LogoBox = new("Frame", { Name = "Logo", Parent = Hero, LayoutOrder = 1, BackgroundTransparency = 1, Size = UDim2.fromOffset(84, 84) })
if Images.logo then
	icon(LogoBox, "logo", 84, WHITE)
else
	text({ Parent = LogoBox, Text = "V", TextSize = 72, FontFace = font(Enum.FontWeight.Bold),
		AutomaticSize = Enum.AutomaticSize.None, Size = UDim2.fromScale(1, 1), TextXAlignment = Enum.TextXAlignment.Center })
end

local Titles = new("Frame", { Parent = Hero, LayoutOrder = 2, BackgroundTransparency = 1, AutomaticSize = Enum.AutomaticSize.XY },
	{ list(Enum.FillDirection.Vertical, 6, Enum.HorizontalAlignment.Center) })
text({ Parent = Titles, LayoutOrder = 1, Text = "VoidHub", TextSize = 30, FontFace = font(Enum.FontWeight.Bold) })
text({ Parent = Titles, LayoutOrder = 2, Text = "Enter your key to continue", TextSize = 15, TextColor3 = C.Sub })

local Form = new("Frame", {
	Name = "Form", Parent = Body, LayoutOrder = 2, BackgroundTransparency = 1,
	Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
}, { pad(0, 32, 26, 32), list(Enum.FillDirection.Vertical, 12, Enum.HorizontalAlignment.Center) })

local Field = new("Frame", {
	Name = "InputKey", Parent = Form, LayoutOrder = 1, Size = UDim2.new(1, 0, 0, 58),
	BackgroundColor3 = C.Field, BorderSizePixel = 0,
}, { corner(16) })
local FieldStroke = stroke(WHITE, 0.86)
FieldStroke.Parent = Field

local keyIconShown = Images.icon_key ~= nil
icon(Field, "icon_key", 20, C.Muted, { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 18, 0.5, 0) })
local KeyBox = new("TextBox", {
	Name = "KeyBox", Parent = Field, BackgroundTransparency = 1, ClearTextOnFocus = false, Text = initialKey or "",
	Position = UDim2.fromOffset(keyIconShown and 50 or 18, 0), Size = UDim2.new(1, (keyIconShown and -50 or -18) - 98, 1, 0),
	PlaceholderText = "Paste your key here", PlaceholderColor3 = C.Faint, TextColor3 = WHITE, TextSize = 16,
	FontFace = font(), TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
})
local PasteBtn = new("TextButton", {
	Name = "PasteBtn", Parent = Field, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
	Size = UDim2.fromOffset(84, 38), BackgroundColor3 = WHITE, BackgroundTransparency = 0.93, AutoButtonColor = false, Text = "",
}, { corner(11), list(Enum.FillDirection.Horizontal, 6, Enum.HorizontalAlignment.Center, Enum.VerticalAlignment.Center) })
icon(PasteBtn, "icon_paste", 15, WHITE, { LayoutOrder = 1 })
text({ Parent = PasteBtn, LayoutOrder = 2, Text = "Paste", TextSize = 14, FontFace = font(Enum.FontWeight.Medium) })
hover(PasteBtn, PasteBtn, { BackgroundTransparency = 0.93 }, { BackgroundTransparency = 0.85 })
pressFx(PasteBtn, 0.94)
KeyBox.Focused:Connect(function() tween(FieldStroke, 0.15, { Transparency = 0.55 }) end)
KeyBox.FocusLost:Connect(function() tween(FieldStroke, 0.2, { Transparency = 0.86 }) end)

local Continue = new("TextButton", {
	Name = "ContinueBtn", Parent = Form, LayoutOrder = 2, Size = UDim2.new(1, 0, 0, 58),
	BackgroundColor3 = WHITE, BorderSizePixel = 0, AutoButtonColor = false, Text = "",
}, { corner(16), list(Enum.FillDirection.Horizontal, 10, Enum.HorizontalAlignment.Center, Enum.VerticalAlignment.Center) })
local ContinueText = text({ Parent = Continue, LayoutOrder = 1, Text = "Continue", TextSize = 17, FontFace = font(Enum.FontWeight.Bold), TextColor3 = C.Card })
local ContinueIcon = icon(Continue, "icon_arrow", 18, C.Card, { LayoutOrder = 2 })
hover(Continue, Continue, { BackgroundColor3 = WHITE }, { BackgroundColor3 = Color3.fromRGB(226, 226, 226) })
pressFx(Continue, 0.985)

local Status = new("Frame", {
	Name = "Status", Parent = Form, LayoutOrder = 3, BackgroundTransparency = 1, Visible = false,
	Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
}, { list(Enum.FillDirection.Horizontal, 8, Enum.HorizontalAlignment.Center, Enum.VerticalAlignment.Center) })
local StatusScale = new("UIScale", { Parent = Status, Scale = 1 })
local StatusIcon = icon(Status, "icon_alert", 15, C.Red, { LayoutOrder = 1 })
local StatusText = text({ Parent = Status, LayoutOrder = 2, Text = "", TextSize = 14, TextColor3 = C.Sub })

local HintBtn = new("TextButton", {
	Name = "HintBtn", Parent = Form, LayoutOrder = 4, Visible = false, AutoButtonColor = false,
	Size = UDim2.new(1, 0, 0, 40), BackgroundColor3 = C.Field, BorderSizePixel = 0, Text = "",
}, { corner(12), list(Enum.FillDirection.Horizontal, 8, Enum.HorizontalAlignment.Center, Enum.VerticalAlignment.Center) })
local HintIcon = icon(HintBtn, "icon_external", 15, C.Link, { LayoutOrder = 1 })
local HintText = text({ Parent = HintBtn, LayoutOrder = 2, Text = "Reset this device", TextSize = 14,
	FontFace = font(Enum.FontWeight.Medium), TextColor3 = C.Link })
hover(HintBtn, HintBtn, { BackgroundColor3 = C.Field }, { BackgroundColor3 = Color3.fromRGB(30, 30, 30) })
local HintScale = new("UIScale", { Parent = HintBtn, Scale = 1 })
pressFx(HintBtn, 0.97)

local hintMode = nil
local function showHintBtn(label, mode)
	if not label then
		HintBtn.Visible = false
		hintMode = nil
		return
	end
	HintText.Text = label
	hintMode = mode or (label == "Reset this device" and "reset" or "retry")
	HintBtn.Visible = true
	HintScale.Scale = 0.95
	HintBtn.BackgroundTransparency = 1
	HintText.TextTransparency = 1
	HintIcon.ImageTransparency = 1
	tween(HintScale, 0.24, { Scale = 1 })
	tween(HintBtn, 0.2, { BackgroundTransparency = 0 })
	tween(HintText, 0.2, { TextTransparency = 0 })
	tween(HintIcon, 0.2, { ImageTransparency = 0 })
end

local Or = new("Frame", { Name = "Or", Parent = Form, LayoutOrder = 5, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 28) })
for _, side in ipairs({ 0, 1 }) do
	new("Frame", {
		Parent = Or, AnchorPoint = Vector2.new(side, 0.5), Position = UDim2.fromScale(side, 0.5),
		Size = UDim2.new(0.5, -82, 0, 1), BackgroundColor3 = WHITE, BackgroundTransparency = 0.9, BorderSizePixel = 0,
	})
end
text({ Parent = Or, Text = "Don't have a key?", TextSize = 13, FontFace = font(Enum.FontWeight.Medium), TextColor3 = C.Muted,
	AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), TextXAlignment = Enum.TextXAlignment.Center })

local Row = new("Frame", { Name = "GetRow", Parent = Form, LayoutOrder = 6, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 68) },
	{ list(Enum.FillDirection.Horizontal, 12) })

local function bigButton(name, order, title, sub, iconName, bg, tc, sc)
	local b = new("TextButton", {
		Name = name, Parent = Row, LayoutOrder = order, Size = UDim2.new(0.5, -6, 1, 0),
		BackgroundColor3 = bg, BorderSizePixel = 0, AutoButtonColor = false, Text = "",
	}, { corner(16) })
	text({ Parent = b, Text = title, TextSize = 16, FontFace = font(Enum.FontWeight.Bold), TextColor3 = tc, Position = UDim2.new(0, 18, 0.5, -19) })
	text({ Parent = b, Text = sub, TextSize = 13, FontFace = font(Enum.FontWeight.Medium), TextColor3 = sc, Position = UDim2.new(0, 18, 0.5, 3) })
	icon(b, iconName, 20, tc, { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -18, 0.5, 0) })
	return b
end

local showPremium = CONFIG.PremiumLink ~= ""

local GetKey = bigButton("GetKeyBtn", 1, "Get Key", "Free via LootLabs", "icon_external", C.Field, WHITE, Color3.fromRGB(138, 138, 138))
local GetStroke = stroke(WHITE, 0.88)
GetStroke.Parent = GetKey
hover(GetKey, GetStroke, { Transparency = 0.88 }, { Transparency = 0.7 })

local Premium
if showPremium then
	Premium = bigButton("PremiumBtn", 2, "Premium", "No key needed", "icon_crown", WHITE, C.GoldText, C.GoldSub)
	local PremiumGrad = new("UIGradient", { Parent = Premium, Color = ColorSequence.new(C.GoldA, C.GoldB) })
	hover(Premium, PremiumGrad, { Rotation = 0 }, { Rotation = 25 })
else
	GetKey.Size = UDim2.new(1, 0, 1, 0)
end

local Footer = new("Frame", {
	Name = "Footer", Parent = Body, LayoutOrder = 3, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 58),
})
new("Frame", { Parent = Footer, Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = WHITE, BackgroundTransparency = 0.93, BorderSizePixel = 0 })
local Links = new("Frame", { Parent = Footer, BackgroundTransparency = 1, Position = UDim2.fromOffset(32, 0), Size = UDim2.new(0.6, 0, 1, 0) },
	{ list(Enum.FillDirection.Horizontal, 20, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center) })
local function footLink(iconName, label, order)
	local b = new("TextButton", {
		Parent = Links, LayoutOrder = order, BackgroundTransparency = 1, AutomaticSize = Enum.AutomaticSize.XY, Text = "",
	}, { list(Enum.FillDirection.Horizontal, 7, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center) })
	local ic = icon(b, iconName, 16, C.Link, { LayoutOrder = 1 })
	local tx = text({ Parent = b, LayoutOrder = 2, Text = label, TextSize = 14, FontFace = font(Enum.FontWeight.Medium), TextColor3 = C.Link })
	b.MouseEnter:Connect(function() tween(tx, 0.15, { TextColor3 = WHITE }) tween(ic, 0.15, { ImageColor3 = WHITE }) end)
	b.MouseLeave:Connect(function() tween(tx, 0.2, { TextColor3 = C.Link }) tween(ic, 0.2, { ImageColor3 = C.Link }) end)
	return b
end
local DiscordBtn = footLink("icon_chat", "Discord", 1)
local WebsiteBtn = footLink("icon_globe", "Website", 2)
text({ Parent = Footer, Text = "Key saved after first use", TextSize = 13, TextColor3 = C.Faint,
	AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -32, 0.5, 0), TextXAlignment = Enum.TextXAlignment.Right })

local CloseBtn = new("TextButton", {
	Name = "CloseBtn", Parent = Card, ZIndex = 5, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -18, 0, 18),
	Size = UDim2.fromOffset(38, 38), BackgroundColor3 = WHITE, BackgroundTransparency = 0.94, AutoButtonColor = false,
	Text = Images.icon_close and "" or "X", TextSize = 15, FontFace = font(Enum.FontWeight.Bold), TextColor3 = Color3.fromRGB(212, 212, 212),
}, { corner(12) })
icon(CloseBtn, "icon_close", 16, Color3.fromRGB(212, 212, 212), { ZIndex = 6, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5) })
hover(CloseBtn, CloseBtn, { BackgroundTransparency = 0.94 }, { BackgroundTransparency = 0.86 })

local connections = {}
table.insert(connections, Card:GetPropertyChangedSignal("AbsoluteSize"):Connect(syncHolder))
table.insert(connections, Camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale))

local function setStatus(msg, color, iconName)
	if not msg or msg == "" then Status.Visible = false return end
	StatusText.Text = msg
	StatusText.TextColor3 = color or C.Sub
	if iconName and Images[iconName] then
		StatusIcon.Image = Images[iconName]
		StatusIcon.ImageColor3 = color or C.Sub
		StatusIcon.Visible = true
	else
		StatusIcon.Visible = false
	end
	Status.Visible = true
	StatusScale.Scale = 0.94
	tween(StatusScale, 0.22, { Scale = 1 })
end

local function copy(value, okMsg)
	if not value or value == "" then setStatus("Link not set yet", C.Amber, "icon_alert") return end
	if setClip then
		pcall(setClip, value)
		setStatus(okMsg, C.Green, "icon_check")
	else
		setStatus(value, C.Sub)
	end
end

local closing = false
local function close()
	if closing then return end
	closing = true
	for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
	tween(Dim, 0.25, { BackgroundTransparency = 1 })
	tween(Scale, 0.25, { Scale = Scale.Scale * 0.92 })
	tween(Card, 0.25, { BackgroundTransparency = 1 })
	for _, d in ipairs(Holder:GetDescendants()) do
		if d:IsA("TextLabel") or d:IsA("TextButton") or d:IsA("TextBox") then
			tween(d, 0.2, { TextTransparency = 1, BackgroundTransparency = 1 })
		elseif d:IsA("ImageLabel") then
			tween(d, 0.2, { ImageTransparency = 1 })
		elseif d:IsA("Frame") then
			tween(d, 0.2, { BackgroundTransparency = 1 })
		elseif d:IsA("UIStroke") then
			tween(d, 0.2, { Transparency = 1 })
		end
	end
	task.delay(0.3, function()
		Gui:Destroy()
		if env.VoidHubKeyUI == Gui then env.VoidHubKeyUI = nil end
	end)
end

local function unlock(key, meta)
	saveKey(key)
	env.VoidHubKey = key
	tween(Continue, 0.2, { BackgroundColor3 = C.Green })
	tween(ContinueText, 0.2, { TextColor3 = WHITE })
	tween(ContinueIcon, 0.2, { ImageColor3 = WHITE })
	local left = meta and formatLeft(meta.secondsLeft)
	if left then
		setStatus("Key accepted · " .. left .. ", loading VoidHub", C.Green, "icon_check")
	else
		setStatus("Key accepted, loading VoidHub", C.Green, "icon_check")
	end
	task.delay(0.6, function()
		close()
		task.spawn(afterValidate, key)
	end)
end

local busy = false
local checkingToken = 0
local function animateChecking()
	checkingToken = checkingToken + 1
	local mine = checkingToken
	task.spawn(function()
		local frames = { "Checking", "Checking.", "Checking..", "Checking..." }
		local i = 1
		while checkingToken == mine do
			ContinueText.Text = frames[i]
			i = i % #frames + 1
			task.wait(0.32)
		end
	end)
end

local function submit()
	if busy or closing then return end
	local key = (KeyBox.Text or ""):gsub("%s+", "")
	if key == "" then setStatus("Paste your key first", C.Amber, "icon_alert") return end
	busy = true
	ContinueIcon.Visible = false
	tween(Continue, 0.2, { BackgroundColor3 = Color3.fromRGB(232, 232, 232) })
	animateChecking()
	setStatus(nil)
	showHintBtn(nil)
	local ok, kind, msg, meta = checkKey(key)
	busy = false
	checkingToken = checkingToken + 1
	ContinueText.Text = "Continue"
	ContinueIcon.Visible = Images.icon_arrow ~= nil
	tween(Continue, 0.2, { BackgroundColor3 = WHITE })
	if ok then
		unlock(key, meta)
	else
		if kind ~= "UNKNOWN" and kind ~= "RATE" then

			local saved = normalizeKey(readSavedKey())
			if saved and saved == key then clearSavedKey() end
		end
		setStatus(msg or "Invalid key", C.Red, "icon_alert")
		shake(Field, 2.2)
		tween(FieldStroke, 0.1, { Color = C.Red, Transparency = 0.3 })
		task.delay(1.2, function() tween(FieldStroke, 0.3, { Color = WHITE, Transparency = 0.86 }) end)
	end
end

Continue.MouseButton1Click:Connect(submit)
PasteBtn.MouseButton1Click:Connect(function()
	local clip = clipboardKey()
	if clip then
		KeyBox.Text = clip
		setStatus("Key pasted. Press Continue.", C.Sub)
		return
	end
	setStatus("Nothing key-shaped on your clipboard.", C.Amber)
	KeyBox:CaptureFocus()
end)
GetKey.MouseButton1Click:Connect(function() copy(CONFIG.LootLabsLink, "LootLabs link copied, open it in your browser") end)
if Premium then Premium.MouseButton1Click:Connect(function() copy(CONFIG.PremiumLink, "Premium link copied") end) end
DiscordBtn.MouseButton1Click:Connect(function() copy(CONFIG.DiscordLink, "Discord link copied") end)
WebsiteBtn.MouseButton1Click:Connect(function() copy(CONFIG.WebsiteLink, "Website link copied") end)
HintBtn.MouseButton1Click:Connect(function()
	if hintMode == "reset" then
		if setClip then pcall(setClip, CONFIG.LootLabsLink) end
		setStatus("Reset link copied. Finish one step on the reward page, or use /key reset-hwid in Discord (once per 24h).", C.Sub, "icon_external")
	else
		submit()
	end
end)
CloseBtn.MouseButton1Click:Connect(close)

do
	local dragging, startInput, startPos
	table.insert(connections, Card.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging, startInput, startPos = true, input.Position, Holder.Position
			tween(CardScale, 0.2, { Scale = 1.015 })
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					tween(CardScale, 0.25, { Scale = 1 })
				end
			end)
		end
	end))
	table.insert(connections, UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local d = input.Position - startInput
			Holder.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
		end
	end))
end

tween(Dim, 0.32, { BackgroundTransparency = 0.45 })
task.defer(function()
	updateScale()
	local target = Scale.Scale
	Scale.Scale = target * 0.9
	Holder.Position = UDim2.new(0.5, 0, 0.5, 24)
	tween(Scale, 0.45, { Scale = target })
	tween(Holder, 0.45, { Position = UDim2.new(0.5, 0, 0.5, 0) })
	popIn(LogoBox, 0.02, 0.7)
	fadeIn(Hero, 0.02, 0.4)
	fadeIn(Form, 0.1, 0.4)
	fadeIn(Footer, 0.18, 0.4)
	fadeIn(CloseBtn, 0.24, 0.3)
	loopTween(Glow, "ImageTransparency", 0.88, 0.7, 2.6, function() return closing end)
	loopTween(Shadow, "ImageTransparency", 0.5, 0.32, 2.6, function() return closing end)
	-- layout settles a frame or two later; keep the card fitted to the screen
	task.delay(0.6, function() if not closing then updateScale() end end)
end)


if suppliedKey then
	KeyBox.Text = suppliedKey
	setStatus("Key prefilled. Press Continue.", C.Sub)
else
	local clip = clipboardKey()
	local savedKey = normalizeKey(readSavedKey())
	if clip then
		KeyBox.Text = clip
		setStatus("Key pasted from your clipboard. Press Continue.", C.Sub)
	elseif savedKey then
		KeyBox.Text = savedKey
		setStatus("Saved key ready. Press Continue.", C.Sub)
	end
end

end

-- Run immediately, and surface any failure instead of dying silently.
local started, startErr = pcall(VoidHubKeySystem, ...)
if not started then
	local msg = "[VoidHub] Key system failed to start: " .. tostring(startErr)
	warn(msg)
	pcall(print, msg)
end
