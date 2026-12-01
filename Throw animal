-- KerrHub (Black & White Aesthetic UI Design)
if not game:IsLoaded() then game.Loaded:Wait() end

local Players = game:GetService("Players")
local rs = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")
local GuiService = game:GetService("GuiService")

local lp = Players.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local controllers = lp:WaitForChild("PlayerScripts"):WaitForChild("Client"):WaitForChild("Controllers")

local env = (type(getgenv) == "function" and getgenv()) or _G
if type(env.KerrHubCleanup) == "function" then
	pcall(env.KerrHubCleanup)
	env.KerrHubCleanup = nil
end

local Config = {
	FolderName = "Kerr hub",
	HubName = "Kerr hub",
	Subtitle = "biyxznd",
	LogoUrl = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/ee9e294b-1188-4e15-a17d-e98e53669cdb.jpeg",
	BackgroundUrl = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/11566d5c1b4f1b9aa309e3bef5ad6bfa.jpg",
	BackgroundTransparency = 0.72,
}

local CFG_NAME = "KerrHub_ThrowFood.json"

local function ensureHubFolder()
	if typeof(makefolder) == "function" then
		pcall(function()
			if not (typeof(isfolder) == "function" and isfolder(Config.FolderName)) then
				makefolder(Config.FolderName)
			end
		end)
	end
end

ensureHubFolder()

local function resolveImageUrl(url, fileName)
	if not url or url == "" then
		return ""
	end
	if typeof(getcustomasset) == "function" and typeof(writefile) == "function" and typeof(game.HttpGet) == "function" then
		local filePath = Config.FolderName .. "/" .. fileName
		local ok, assetId = pcall(function()
			local imageBytes = game:HttpGet(url)
			writefile(filePath, imageBytes)
			return getcustomasset(filePath)
		end)
		if ok and assetId then
			return assetId
		end
	end
	return url
end

local ResolvedBrandLogo = resolveImageUrl(Config.LogoUrl, "kerr_hub_logo.jpeg")
local ResolvedBackground = resolveImageUrl(Config.BackgroundUrl, "kerr_hub_bg.jpeg")

local function getGuiParent()
	if typeof(gethui) == "function" then
		local ok, hui = pcall(gethui)
		if ok and hui then
			return hui
		end
	end
	local okCore, core = pcall(function()
		return CoreGui
	end)
	if okCore and core then
		return core
	end
	return pg
end

local parentGui = getGuiParent()

pcall(function()
	if parentGui and parentGui:FindFirstChild("KerrHubUI") then
		parentGui.KerrHubUI:Destroy()
	end
end)
pcall(function()
	if parentGui and parentGui:FindFirstChild("KerrHubGui") then
		parentGui.KerrHubGui:Destroy()
	end
end)
pcall(function()
	if CoreGui:FindFirstChild("KerrHubUI") then CoreGui.KerrHubUI:Destroy() end
	if CoreGui:FindFirstChild("KerrHubGui") then CoreGui.KerrHubGui:Destroy() end
end)
if pg:FindFirstChild("KerrHubUI") then pg.KerrHubUI:Destroy() end
if pg:FindFirstChild("KerrHubGui") then pg.KerrHubGui:Destroy() end

local Theme = {
	Window = Color3.fromRGB(10, 10, 12),
	Sidebar = Color3.fromRGB(14, 14, 17),
	Row = Color3.fromRGB(20, 20, 24),
	RowHover = Color3.fromRGB(28, 28, 34),
	Well = Color3.fromRGB(14, 14, 18),
	Border = Color3.fromRGB(255, 255, 255),
	Accent = Color3.fromRGB(235, 235, 240),
	AccentSoft = Color3.fromRGB(255, 255, 255),
	AccentBright = Color3.fromRGB(255, 255, 255),
	Text = Color3.fromRGB(255, 255, 255),
	Muted = Color3.fromRGB(170, 170, 178),
	Dim = Color3.fromRGB(125, 125, 134),
	TrackOff = Color3.fromRGB(38, 38, 44),
	KnobOff = Color3.fromRGB(165, 165, 174),
	KnobOn = Color3.fromRGB(10, 10, 12),
	Amber = Color3.fromRGB(220, 220, 226),
	Danger = Color3.fromRGB(255, 120, 120),
	DangerBg = Color3.fromRGB(36, 18, 20),
}

local fBold = Enum.Font.GothamBold
local fSemi = Enum.Font.GothamMedium
local fMono = Enum.Font.Code

local State = {
	AutoThrow = false,
	InstantThrow = false,
	AlwaysPerfect = true,
	Target = "Manual",
	ThrowDelay = 0.20,
	ThrowPower = 100,

	AutoTrain = false,
	AutoCycle = false,
	AutoClaim = false,
	AntiAfk = true,
	TrainTime = 20,
	ThrowCatches = 5,

	AutoEquipBest = false,
	AutoSell = false,
	KeepMutated = true,
	KeepRarity = "Rare",
	AutoBuyFood = false,
	AutoUpStand = false,
	AutoUpFence = false,

	AutoPlacePieces = false,
	AutoFreezeZones = false,
	AutoAdvent = false,
	AutoIceMonster = false,

	AutoSave = true,
	CooldownHud = true,
	BgTransparency = math.clamp(math.floor((Config.BackgroundTransparency or 0.72) * 100 + 0.5), 0, 70),
	BorderGlow = true,
	GlowSpeed = 90,
	UiScale = 1.0,
	ScaleLabel = "100%",
	ToggleKey = Enum.KeyCode.RightShift,
}

local SavedKeys = {
	"AutoThrow", "InstantThrow", "AlwaysPerfect", "Target", "ThrowDelay", "ThrowPower",
	"AutoTrain", "AutoCycle", "AutoClaim", "AntiAfk", "TrainTime", "ThrowCatches",
	"AutoEquipBest", "AutoSell", "KeepMutated", "KeepRarity", "AutoBuyFood", "AutoUpStand", "AutoUpFence",
	"AutoPlacePieces", "AutoFreezeZones", "AutoAdvent", "AutoIceMonster",
	"AutoSave", "CooldownHud", "BgTransparency", "BorderGlow", "GlowSpeed", "UiScale", "ScaleLabel",
}

local function saveCfg()
	if not State.AutoSave or typeof(writefile) ~= "function" then return end
	local out = { ToggleKey = State.ToggleKey.Name }
	for _, k in pairs(SavedKeys) do
		out[k] = State[k]
	end
	pcall(writefile, CFG_NAME, HttpService:JSONEncode(out))
end

local function loadCfg()
	if typeof(isfile) ~= "function" or typeof(readfile) ~= "function" then return end
	local ok, exists = pcall(isfile, CFG_NAME)
	if not ok or not exists then return end
	local okR, raw = pcall(readfile, CFG_NAME)
	if not okR or type(raw) ~= "string" or raw == "" then return end
	local okD, data = pcall(HttpService.JSONDecode, HttpService, raw)
	if not okD or type(data) ~= "table" then return end

	for _, k in pairs(SavedKeys) do
		if data[k] ~= nil and type(data[k]) == type(State[k]) then
			State[k] = data[k]
		end
	end
	if type(data.ToggleKey) == "string" then
		pcall(function()
			local kc = Enum.KeyCode[data.ToggleKey]
			if kc then State.ToggleKey = kc end
		end)
	end
end

loadCfg()

local conns = {}
local function track(c)
	table.insert(conns, c)
	return c
end

local function tw(obj, dur, props, style, dir)
	local t = TweenService:Create(obj, TweenInfo.new(dur, style or Enum.EasingStyle.Quart, dir or Enum.EasingDirection.Out), props)
	t:Play()
	return t
end

local function corner(p, px, sc)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(sc or 0, px or 0)
	c.Parent = p
	return c
end

local function stroke(p, col, thick, tr)
	local s = Instance.new("UIStroke")
	s.Color = col
	s.Thickness = thick
	s.Transparency = tr or 0
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	s.Parent = p
	return s
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "KerrHubUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = parentGui

local alive = true
track(ScreenGui.Destroying:Connect(function()
	alive = false
end))
track(ScreenGui:GetPropertyChangedSignal("Enabled"):Connect(function()
	if alive and not ScreenGui.Enabled then
		ScreenGui.Enabled = true
	end
end))

local PANEL_WIDTH = 960
local PANEL_HEIGHT = 560

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.fromOffset(PANEL_WIDTH, PANEL_HEIGHT)
MainFrame.Position = UDim2.new(0.5, -math.floor(PANEL_WIDTH / 2), 0.5, -math.floor(PANEL_HEIGHT / 2))
MainFrame.BackgroundColor3 = Theme.Window
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Active = true
MainFrame.Visible = true
MainFrame.ZIndex = 2
MainFrame.Parent = ScreenGui
corner(MainFrame, 14, 0)

local WinScale = Instance.new("UIScale")
WinScale.Name = "WinScale"
WinScale.Parent = MainFrame

local MainStroke = stroke(MainFrame, Color3.fromRGB(245, 245, 247), 1, 0.84)

local isMobile = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled

local function getScale()
	local cam = workspace.CurrentCamera
	local vp = cam and cam.ViewportSize or Vector2.new(1920, 1080)
	local pad = isMobile and 16 or 32
	local fit = math.min((vp.X - pad) / PANEL_WIDTH, (vp.Y - pad) / PANEL_HEIGHT, 1.0)
	return math.clamp(fit * State.UiScale, 0.42, 1.35)
end
WinScale.Scale = getScale()

local BackgroundImage = Instance.new("ImageLabel")
BackgroundImage.Name = "BackgroundImage"
BackgroundImage.Size = UDim2.fromScale(1, 1)
BackgroundImage.Position = UDim2.fromScale(0, 0)
BackgroundImage.BackgroundTransparency = 1
BackgroundImage.BorderSizePixel = 0
BackgroundImage.Image = ResolvedBackground
BackgroundImage.ImageColor3 = Color3.fromRGB(220, 220, 225)
BackgroundImage.ScaleType = Enum.ScaleType.Crop
BackgroundImage.ZIndex = 0
BackgroundImage.Parent = MainFrame
corner(BackgroundImage, 14, 0)

local BackgroundTint = Instance.new("Frame")
BackgroundTint.Name = "BackgroundTint"
BackgroundTint.Size = UDim2.fromScale(1, 1)
BackgroundTint.Position = UDim2.fromScale(0, 0)
BackgroundTint.BackgroundColor3 = Color3.fromRGB(8, 8, 10)
BackgroundTint.BackgroundTransparency = math.clamp(State.BgTransparency / 100, 0, 1)
BackgroundTint.BorderSizePixel = 0
BackgroundTint.ZIndex = 1
BackgroundTint.Parent = MainFrame
corner(BackgroundTint, 14, 0)

local TopBar = Instance.new("Frame")
TopBar.Name = "TopBar"
TopBar.Size = UDim2.new(1, 0, 0, 62)
TopBar.Position = UDim2.fromOffset(0, 0)
TopBar.BackgroundColor3 = Color3.fromRGB(16, 16, 19)
TopBar.BackgroundTransparency = 0.25
TopBar.BorderSizePixel = 0
TopBar.ZIndex = 3
TopBar.Parent = MainFrame

local TopDivider = Instance.new("Frame")
TopDivider.Name = "TopDivider"
TopDivider.Size = UDim2.new(1, 0, 0, 1)
TopDivider.Position = UDim2.new(0, 0, 1, -1)
TopDivider.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
TopDivider.BackgroundTransparency = 0.88
TopDivider.BorderSizePixel = 0
TopDivider.ZIndex = 4
TopDivider.Parent = TopBar

local BrandLogo = Instance.new("ImageLabel")
BrandLogo.Name = "BrandLogo"
BrandLogo.Size = UDim2.fromOffset(38, 38)
BrandLogo.Position = UDim2.fromOffset(16, 12)
BrandLogo.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
BrandLogo.BorderSizePixel = 0
BrandLogo.Image = ResolvedBrandLogo
BrandLogo.ScaleType = Enum.ScaleType.Crop
BrandLogo.ZIndex = 4
BrandLogo.Parent = TopBar
corner(BrandLogo, 10, 0)
stroke(BrandLogo, Color3.fromRGB(255, 255, 255), 1, 0.45)

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Name = "TitleLabel"
TitleLabel.Size = UDim2.fromOffset(220, 22)
TitleLabel.Position = UDim2.fromOffset(64, 11)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = string.upper(Config.HubName)
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 16
TitleLabel.Font = fBold
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.ZIndex = 4
TitleLabel.Parent = TopBar

local SubtitleLabel = Instance.new("TextLabel")
SubtitleLabel.Name = "SubtitleLabel"
SubtitleLabel.Size = UDim2.fromOffset(220, 16)
SubtitleLabel.Position = UDim2.fromOffset(64, 33)
SubtitleLabel.BackgroundTransparency = 1
SubtitleLabel.Text = string.upper(Config.Subtitle)
SubtitleLabel.TextColor3 = Color3.fromRGB(165, 165, 172)
SubtitleLabel.TextSize = 10
SubtitleLabel.Font = fSemi
SubtitleLabel.TextXAlignment = Enum.TextXAlignment.Left
SubtitleLabel.ZIndex = 4
SubtitleLabel.Parent = TopBar

local StatusBadge = Instance.new("TextLabel")
StatusBadge.Name = "StatusBadge"
StatusBadge.Size = UDim2.fromOffset(72, 26)
StatusBadge.Position = UDim2.new(1, -330, 0.5, -13)
StatusBadge.BackgroundColor3 = Color3.fromRGB(24, 24, 28)
StatusBadge.BackgroundTransparency = 0.15
StatusBadge.Text = "IDLE"
StatusBadge.TextColor3 = Theme.Muted
StatusBadge.Font = fMono
StatusBadge.TextSize = 11
StatusBadge.ZIndex = 5
StatusBadge.Parent = TopBar
corner(StatusBadge, 7, 0)
stroke(StatusBadge, Color3.fromRGB(255, 255, 255), 1, 0.75)

local SearchBox = Instance.new("TextBox")
SearchBox.Name = "SearchBox"
SearchBox.Size = UDim2.fromOffset(190, 32)
SearchBox.Position = UDim2.new(1, -246, 0.5, -16)
SearchBox.BackgroundColor3 = Color3.fromRGB(24, 24, 28)
SearchBox.BackgroundTransparency = 0.15
SearchBox.BorderSizePixel = 0
SearchBox.ClearTextOnFocus = false
SearchBox.PlaceholderText = "SEARCH..."
SearchBox.PlaceholderColor3 = Color3.fromRGB(135, 135, 144)
SearchBox.Text = ""
SearchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
SearchBox.TextSize = 11
SearchBox.Font = fSemi
SearchBox.TextXAlignment = Enum.TextXAlignment.Left
SearchBox.ZIndex = 5
SearchBox.Parent = TopBar
corner(SearchBox, 8, 0)

local SearchStroke = stroke(SearchBox, Color3.fromRGB(255, 255, 255), 1, 0.72)

local SearchPadding = Instance.new("UIPadding")
SearchPadding.PaddingLeft = UDim.new(0, 10)
SearchPadding.PaddingRight = UDim.new(0, 10)
SearchPadding.Parent = SearchBox

local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Size = UDim2.fromOffset(32, 32)
CloseButton.Position = UDim2.new(1, -46, 0.5, -16)
CloseButton.BackgroundColor3 = Color3.fromRGB(24, 24, 28)
CloseButton.BackgroundTransparency = 0.15
CloseButton.BorderSizePixel = 0
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 13
CloseButton.Font = fBold
CloseButton.AutoButtonColor = true
CloseButton.ZIndex = 5
CloseButton.Parent = TopBar
corner(CloseButton, 8, 0)
stroke(CloseButton, Color3.fromRGB(255, 255, 255), 1, 0.72)

local Rail = Instance.new("Frame")
Rail.Name = "Rail"
Rail.Size = UDim2.new(0, 168, 1, -63)
Rail.Position = UDim2.fromOffset(0, 63)
Rail.BackgroundColor3 = Color3.fromRGB(14, 14, 17)
Rail.BackgroundTransparency = 0.32
Rail.BorderSizePixel = 0
Rail.ZIndex = 3
Rail.Parent = MainFrame

local RailDivider = Instance.new("Frame")
RailDivider.Name = "RailDivider"
RailDivider.Size = UDim2.new(0, 1, 1, 0)
RailDivider.Position = UDim2.new(1, -1, 0, 0)
RailDivider.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
RailDivider.BackgroundTransparency = 0.88
RailDivider.BorderSizePixel = 0
RailDivider.ZIndex = 4
RailDivider.Parent = Rail

local NavTitle = Instance.new("TextLabel")
NavTitle.Name = "NavTitle"
NavTitle.Size = UDim2.new(1, -24, 0, 18)
NavTitle.Position = UDim2.fromOffset(14, 14)
NavTitle.BackgroundTransparency = 1
NavTitle.Text = "INDEX"
NavTitle.TextColor3 = Color3.fromRGB(130, 130, 138)
NavTitle.TextSize = 10
NavTitle.Font = fBold
NavTitle.TextXAlignment = Enum.TextXAlignment.Left
NavTitle.ZIndex = 4
NavTitle.Parent = Rail

local NavButtonsFrame = Instance.new("Frame")
NavButtonsFrame.Name = "NavButtons"
NavButtonsFrame.Size = UDim2.new(1, -20, 1, -136)
NavButtonsFrame.Position = UDim2.fromOffset(10, 36)
NavButtonsFrame.BackgroundTransparency = 1
NavButtonsFrame.ZIndex = 4
NavButtonsFrame.Parent = Rail

local NavLayout = Instance.new("UIListLayout")
NavLayout.Padding = UDim.new(0, 5)
NavLayout.SortOrder = Enum.SortOrder.LayoutOrder
NavLayout.Parent = NavButtonsFrame

local DISCORD_CODE = "QxRKp9wNeE"
local DISCORD_URL = "https://discord.gg/" .. DISCORD_CODE

local DiscordSideBtn = Instance.new("TextButton")
DiscordSideBtn.Name = "DiscordBtn"
DiscordSideBtn.Size = UDim2.new(1, -20, 0, 28)
DiscordSideBtn.Position = UDim2.new(0, 10, 1, -86)
DiscordSideBtn.BackgroundColor3 = Color3.fromRGB(24, 24, 28)
DiscordSideBtn.BackgroundTransparency = 0.2
DiscordSideBtn.Text = "DISCORD"
DiscordSideBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
DiscordSideBtn.Font = fBold
DiscordSideBtn.TextSize = 10
DiscordSideBtn.AutoButtonColor = false
DiscordSideBtn.ZIndex = 5
DiscordSideBtn.Parent = Rail
corner(DiscordSideBtn, 7, 0)
stroke(DiscordSideBtn, Color3.fromRGB(255, 255, 255), 1, 0.72)

local discordCooldown = false
DiscordSideBtn.MouseButton1Click:Connect(function()
	if discordCooldown then return end
	discordCooldown = true

	local copied = false
	pcall(function()
		local clip = setclipboard or toclipboard or (Clipboard and Clipboard.set)
		if type(clip) == "function" then
			clip(DISCORD_URL)
			copied = true
		end
	end)

	if not isMobile then
		local req = (type(request) == "function" and request)
			or (type(http_request) == "function" and http_request)
			or (syn and type(syn.request) == "function" and syn.request)
			or (http and type(http.request) == "function" and http.request)
		if req then
			task.spawn(function()
				local ok, res = pcall(req, {
					Url = "http://127.0.0.1:6463/rpc?v=1",
					Method = "POST",
					Headers = {
						["Content-Type"] = "application/json",
						["Origin"] = "https://discord.com",
					},
					Body = HttpService:JSONEncode({
						cmd = "INVITE_BROWSER",
						nonce = HttpService:GenerateGUID(false),
						args = { code = DISCORD_CODE },
					}),
				})
				if ok and res and (res.StatusCode == 200 or res.Success) then
					DiscordSideBtn.Text = "OPENED!"
				end
			end)
		end
	end

	DiscordSideBtn.Text = copied and "COPIED!" or DISCORD_CODE
	task.delay(2.2, function()
		if DiscordSideBtn and DiscordSideBtn.Parent then
			DiscordSideBtn.Text = "DISCORD"
		end
		discordCooldown = false
	end)
end)

local FooterInfo = Instance.new("TextLabel")
FooterInfo.Name = "FooterInfo"
FooterInfo.Size = UDim2.new(1, -24, 0, 26)
FooterInfo.Position = UDim2.new(0, 12, 1, -52)
FooterInfo.BackgroundTransparency = 1
FooterInfo.Text = "IDLE • " .. (isMobile and "TAP ICON" or string.upper(State.ToggleKey.Name))
FooterInfo.TextColor3 = Color3.fromRGB(145, 145, 152)
FooterInfo.TextSize = 10
FooterInfo.Font = fSemi
FooterInfo.TextXAlignment = Enum.TextXAlignment.Left
FooterInfo.ZIndex = 4
FooterInfo.Parent = Rail

local ContentArea = Instance.new("ScrollingFrame")
ContentArea.Name = "ContentArea"
ContentArea.Size = UDim2.new(1, -186, 1, -79)
ContentArea.Position = UDim2.fromOffset(178, 71)
ContentArea.BackgroundTransparency = 1
ContentArea.BorderSizePixel = 0
ContentArea.ScrollBarThickness = 3
ContentArea.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
ContentArea.CanvasSize = UDim2.new(0, 0, 0, 0)
ContentArea.AutomaticCanvasSize = Enum.AutomaticSize.Y
ContentArea.ZIndex = 3
ContentArea.Parent = MainFrame

local ContentLayout = Instance.new("UIListLayout")
ContentLayout.Padding = UDim.new(0, 14)
ContentLayout.SortOrder = Enum.SortOrder.LayoutOrder
ContentLayout.Parent = ContentArea

local insetY = GuiService:GetGuiInset().Y
local HUD_POS = UDim2.fromOffset(14, (insetY > 0 and insetY or 58) + 12)

local HudBox = Instance.new("Frame")
HudBox.Name = "CooldownHud"
HudBox.Size = UDim2.fromOffset(196, 130)
HudBox.Position = HUD_POS
HudBox.BackgroundColor3 = Color3.fromRGB(12, 12, 15)
HudBox.BackgroundTransparency = 0.12
HudBox.BorderSizePixel = 0
HudBox.Active = true
HudBox.Visible = false
HudBox.ZIndex = 20
HudBox.Parent = ScreenGui
corner(HudBox, 10, 0)

local HudScale = Instance.new("UIScale")
HudScale.Name = "HudScale"
HudScale.Scale = math.clamp(getScale(), 0.62, 1.0)
HudScale.Parent = HudBox

local HudStroke = stroke(HudBox, Color3.fromRGB(255, 255, 255), 1.2, 0.55)

local HudDot = Instance.new("Frame")
HudDot.Size = UDim2.fromOffset(7, 7)
HudDot.Position = UDim2.fromOffset(10, 14)
HudDot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
HudDot.BorderSizePixel = 0
HudDot.ZIndex = 21
HudDot.Parent = HudBox
corner(HudDot, 0, 1)

local HudModeLbl = Instance.new("TextLabel")
HudModeLbl.Size = UDim2.fromOffset(96, 18)
HudModeLbl.Position = UDim2.fromOffset(22, 8)
HudModeLbl.BackgroundTransparency = 1
HudModeLbl.Text = "Auto Cycle"
HudModeLbl.TextColor3 = Theme.Text
HudModeLbl.Font = fBold
HudModeLbl.TextSize = 12
HudModeLbl.TextXAlignment = Enum.TextXAlignment.Left
HudModeLbl.ZIndex = 21
HudModeLbl.Parent = HudBox

local HudPhasePill = Instance.new("TextLabel")
HudPhasePill.Size = UDim2.fromOffset(62, 18)
HudPhasePill.Position = UDim2.new(1, -72, 0, 8)
HudPhasePill.BackgroundColor3 = Color3.fromRGB(24, 24, 28)
HudPhasePill.BackgroundTransparency = 0.15
HudPhasePill.Text = "TRAIN"
HudPhasePill.TextColor3 = Theme.Text
HudPhasePill.Font = fMono
HudPhasePill.TextSize = 10
HudPhasePill.ZIndex = 21
HudPhasePill.Parent = HudBox
corner(HudPhasePill, 5, 0)
local HudPhaseStroke = stroke(HudPhasePill, Color3.fromRGB(255, 255, 255), 1, 0.65)

local HudRule = Instance.new("Frame")
HudRule.Size = UDim2.new(1, -20, 0, 1)
HudRule.Position = UDim2.fromOffset(10, 32)
HudRule.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
HudRule.BackgroundTransparency = 0.85
HudRule.BorderSizePixel = 0
HudRule.ZIndex = 21
HudRule.Parent = HudBox

local HudTimerLbl = Instance.new("TextLabel")
HudTimerLbl.Size = UDim2.fromOffset(88, 16)
HudTimerLbl.Position = UDim2.fromOffset(10, 38)
HudTimerLbl.BackgroundTransparency = 1
HudTimerLbl.Text = "Next: Throw"
HudTimerLbl.TextColor3 = Theme.Muted
HudTimerLbl.Font = fSemi
HudTimerLbl.TextSize = 11
HudTimerLbl.TextXAlignment = Enum.TextXAlignment.Left
HudTimerLbl.ZIndex = 21
HudTimerLbl.Parent = HudBox

local HudTimerVal = Instance.new("TextLabel")
HudTimerVal.Size = UDim2.fromOffset(88, 16)
HudTimerVal.Position = UDim2.new(1, -98, 0, 38)
HudTimerVal.BackgroundTransparency = 1
HudTimerVal.Text = "20.0s"
HudTimerVal.TextColor3 = Theme.Text
HudTimerVal.Font = fMono
HudTimerVal.TextSize = 11
HudTimerVal.TextXAlignment = Enum.TextXAlignment.Right
HudTimerVal.ZIndex = 21
HudTimerVal.Parent = HudBox

local HudBar = Instance.new("Frame")
HudBar.Size = UDim2.new(1, -20, 0, 5)
HudBar.Position = UDim2.fromOffset(10, 58)
HudBar.BackgroundColor3 = Theme.TrackOff
HudBar.BorderSizePixel = 0
HudBar.ZIndex = 21
HudBar.Parent = HudBox
corner(HudBar, 0, 1)

local HudFill = Instance.new("Frame")
HudFill.Size = UDim2.fromScale(0, 1)
HudFill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
HudFill.BorderSizePixel = 0
HudFill.ZIndex = 22
HudFill.Parent = HudBar
corner(HudFill, 0, 1)

local HudCdLbl = Instance.new("TextLabel")
HudCdLbl.Size = UDim2.fromOffset(85, 22)
HudCdLbl.Position = UDim2.fromOffset(10, 72)
HudCdLbl.BackgroundColor3 = Theme.Well
HudCdLbl.BackgroundTransparency = 0.2
HudCdLbl.Text = "CD: Ready"
HudCdLbl.TextColor3 = Theme.Text
HudCdLbl.Font = fMono
HudCdLbl.TextSize = 10
HudCdLbl.ZIndex = 21
HudCdLbl.Parent = HudBox
corner(HudCdLbl, 6, 0)

local HudStatLbl = Instance.new("TextLabel")
HudStatLbl.Size = UDim2.fromOffset(85, 22)
HudStatLbl.Position = UDim2.fromOffset(101, 72)
HudStatLbl.BackgroundColor3 = Theme.Well
HudStatLbl.BackgroundTransparency = 0.2
HudStatLbl.Text = "Cycles: 0"
HudStatLbl.TextColor3 = Theme.Muted
HudStatLbl.Font = fMono
HudStatLbl.TextSize = 10
HudStatLbl.ZIndex = 21
HudStatLbl.Parent = HudBox
corner(HudStatLbl, 6, 0)

local HudTotalLbl = Instance.new("TextLabel")
HudTotalLbl.Size = UDim2.new(1, -20, 0, 21)
HudTotalLbl.Position = UDim2.fromOffset(10, 99)
HudTotalLbl.BackgroundColor3 = Theme.Well
HudTotalLbl.BackgroundTransparency = 0.2
HudTotalLbl.Text = "Total Catches: 0"
HudTotalLbl.TextColor3 = Theme.Muted
HudTotalLbl.Font = fMono
HudTotalLbl.TextSize = 10
HudTotalLbl.ZIndex = 21
HudTotalLbl.Parent = HudBox
corner(HudTotalLbl, 6, 0)

local function updateAlpha()
	BackgroundTint.BackgroundTransparency = math.clamp(State.BgTransparency / 100, 0, 0.95)
end

local function anyRunning()
	return State.AutoThrow or State.AutoTrain or State.AutoCycle
		or State.AutoEquipBest or State.AutoSell or State.AutoBuyFood
		or State.AutoUpStand or State.AutoUpFence
		or State.AutoPlacePieces or State.AutoFreezeZones or State.AutoAdvent or State.AutoIceMonster
end

local function updateStatus()
	local on = anyRunning()
	StatusBadge.Text = on and "ACTIVE" or "IDLE"
	StatusBadge.TextColor3 = on and Color3.fromRGB(255, 255, 255) or Theme.Muted
	StatusBadge.BackgroundColor3 = on and Color3.fromRGB(36, 36, 42) or Color3.fromRGB(24, 24, 28)
	FooterInfo.Text = (on and "ACTIVE" or "IDLE") .. " • " .. (isMobile and "TAP ICON" or string.upper(State.ToggleKey.Name))
	HudBox.Visible = State.CooldownHud and (State.AutoCycle or State.AutoThrow or State.AutoTrain)
end

local function updateGlow()
	MainStroke.Transparency = State.BorderGlow and 0.65 or 0.9
	HudStroke.Transparency = State.BorderGlow and 0.45 or 0.85
end

local function matchesSearchQuery(instanceObj, queryLower)
	if queryLower == "" then
		return true
	end
	if string.find(string.lower(instanceObj.Name), queryLower, 1, true) then
		return true
	end
	if instanceObj:IsA("TextLabel") or instanceObj:IsA("TextButton") or instanceObj:IsA("TextBox") then
		if string.find(string.lower(instanceObj.Text), queryLower, 1, true) then
			return true
		end
	end
	for _, desc in ipairs(instanceObj:GetDescendants()) do
		if desc:IsA("TextLabel") or desc:IsA("TextButton") or desc:IsA("TextBox") then
			if string.find(string.lower(desc.Text), queryLower, 1, true) then
				return true
			end
		end
	end
	return false
end

local tabs = {}
local curTab = ""

local function filterContentElements()
	local queryLower = string.lower((string.gsub(SearchBox.Text, "^%s*(.-)%s*$", "%1")))
	for _, tab in ipairs(tabs) do
		local isSelectedTab = (tab.id == curTab)
		if queryLower == "" then
			tab.page.Visible = isSelectedTab
			for _, child in ipairs(tab.page:GetChildren()) do
				if child:IsA("GuiObject") then
					child.Visible = true
				end
			end
		else
			local anyMatchInTab = false
			for _, child in ipairs(tab.page:GetChildren()) do
				if child:IsA("GuiObject") then
					local matched = matchesSearchQuery(child, queryLower)
					child.Visible = matched
					if matched then
						anyMatchInTab = true
					end
				end
			end
			tab.page.Visible = anyMatchInTab
		end
	end
end

local function selectTab(id)
	if curTab == id then return end
	curTab = id
	for _, tab in ipairs(tabs) do
		local picked = tab.id == id
		if picked then
			tab.btn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
			tab.btn.TextColor3 = Color3.fromRGB(10, 10, 12)
			tab.bar.BackgroundColor3 = Color3.fromRGB(10, 10, 12)
			tab.bar.Visible = true
		else
			tab.btn.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
			tab.btn.TextColor3 = Color3.fromRGB(185, 185, 192)
			tab.bar.Visible = false
		end
	end
	filterContentElements()
end

local function makeTab(id, title)
	local idx = #tabs + 1

	local btn = Instance.new("TextButton")
	btn.Name = "Tab_" .. id
	btn.Size = UDim2.new(1, 0, 0, 34)
	btn.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
	btn.BackgroundTransparency = 0.1
	btn.BorderSizePixel = 0
	btn.Text = "   " .. string.upper(title)
	btn.TextColor3 = Color3.fromRGB(185, 185, 192)
	btn.TextSize = 11
	btn.Font = fBold
	btn.TextXAlignment = Enum.TextXAlignment.Left
	btn.AutoButtonColor = false
	btn.LayoutOrder = idx
	btn.ZIndex = 4
	btn.Parent = NavButtonsFrame
	corner(btn, 8, 0)

	local bar = Instance.new("Frame")
	bar.Name = "Indicator"
	bar.Size = UDim2.fromOffset(4, 16)
	bar.Position = UDim2.fromOffset(8, 9)
	bar.BackgroundColor3 = Color3.fromRGB(10, 10, 12)
	bar.BorderSizePixel = 0
	bar.Visible = false
	bar.ZIndex = 5
	bar.Parent = btn
	corner(bar, 1, 0)

	local page = Instance.new("Frame")
	page.Name = "Page_" .. id
	page.Size = UDim2.new(1, -10, 0, 0)
	page.BackgroundTransparency = 1
	page.BorderSizePixel = 0
	page.AutomaticSize = Enum.AutomaticSize.Y
	page.Visible = false
	page.LayoutOrder = idx
	page.ZIndex = 3
	page.Parent = ContentArea

	local lay = Instance.new("UIListLayout", page)
	lay.Padding = UDim.new(0, 8)
	lay.SortOrder = Enum.SortOrder.LayoutOrder

	btn.MouseButton1Click:Connect(function()
		selectTab(id)
	end)

	table.insert(tabs, { id = id, title = title, order = idx, btn = btn, bar = bar, page = page })
	return page
end

local function addToggle(parent, order, text, key, cb)
	local row = Instance.new("TextButton")
	row.Name = "Toggle_" .. key
	row.Size = UDim2.new(1, 0, 0, 44)
	row.BackgroundColor3 = Theme.Row
	row.BackgroundTransparency = 0.14
	row.Text = ""
	row.AutoButtonColor = false
	row.LayoutOrder = order
	row.ZIndex = 4
	row.Parent = parent
	corner(row, 9, 0)
	stroke(row, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -72, 1, 0)
	lbl.Position = UDim2.fromOffset(14, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = Theme.Text
	lbl.Font = fSemi
	lbl.TextSize = 13
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.ZIndex = 5
	lbl.Parent = row

	local trk = Instance.new("Frame")
	trk.Size = UDim2.fromOffset(42, 22)
	trk.Position = UDim2.new(1, -54, 0.5, -11)
	trk.BackgroundColor3 = Theme.TrackOff
	trk.BorderSizePixel = 0
	trk.ZIndex = 5
	trk.Parent = row
	corner(trk, 0, 1)
	local trkStroke = stroke(trk, Color3.fromRGB(255, 255, 255), 1, 0.7)

	local knob = Instance.new("Frame")
	knob.Size = UDim2.fromOffset(16, 16)
	knob.Position = UDim2.fromOffset(3, 3)
	knob.BackgroundColor3 = Theme.KnobOff
	knob.BorderSizePixel = 0
	knob.ZIndex = 6
	knob.Parent = trk
	corner(knob, 0, 1)

	local function draw(v, snap)
		if snap then
			trk.BackgroundColor3 = v and Color3.fromRGB(255, 255, 255) or Theme.TrackOff
			trkStroke.Transparency = v and 0.2 or 0.7
			knob.Position = v and UDim2.fromOffset(23, 3) or UDim2.fromOffset(3, 3)
			knob.BackgroundColor3 = v and Theme.KnobOn or Theme.KnobOff
		else
			tw(trk, 0.16, { BackgroundColor3 = v and Color3.fromRGB(255, 255, 255) or Theme.TrackOff })
			tw(trkStroke, 0.16, { Transparency = v and 0.2 or 0.7 })
			tw(knob, 0.16, {
				Position = v and UDim2.fromOffset(23, 3) or UDim2.fromOffset(3, 3),
				BackgroundColor3 = v and Theme.KnobOn or Theme.KnobOff,
			}, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
		end
	end

	draw(State[key] == true, true)
	row.MouseEnter:Connect(function() tw(row, 0.1, { BackgroundColor3 = Theme.RowHover }) end)
	row.MouseLeave:Connect(function() tw(row, 0.1, { BackgroundColor3 = Theme.Row }) end)
	row.MouseButton1Click:Connect(function()
		local nxt = not State[key]
		State[key] = nxt
		draw(nxt, false)
		updateStatus()
		if key ~= "AutoSave" then saveCfg() end
		if cb then cb(nxt) end
	end)
end

local function addSlider(parent, order, text, key, minV, maxV, step, suffix, fmt, cb)
	local row = Instance.new("Frame")
	row.Name = "Slider_" .. key
	row.Size = UDim2.new(1, 0, 0, 56)
	row.BackgroundColor3 = Theme.Row
	row.BackgroundTransparency = 0.14
	row.BorderSizePixel = 0
	row.LayoutOrder = order
	row.ZIndex = 4
	row.Parent = parent
	corner(row, 9, 0)
	stroke(row, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -92, 0, 18)
	lbl.Position = UDim2.fromOffset(14, 8)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = Theme.Text
	lbl.Font = fSemi
	lbl.TextSize = 13
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.ZIndex = 5
	lbl.Parent = row

	local valLbl = Instance.new("TextLabel")
	valLbl.Size = UDim2.fromOffset(64, 20)
	valLbl.Position = UDim2.new(1, -78, 0, 7)
	valLbl.BackgroundColor3 = Theme.Well
	valLbl.BackgroundTransparency = 0.2
	valLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	valLbl.Font = fMono
	valLbl.TextSize = 11
	valLbl.ZIndex = 5
	valLbl.Parent = row
	corner(valLbl, 5, 0)

	local hit = Instance.new("TextButton")
	hit.Size = UDim2.new(1, -24, 0, 26)
	hit.Position = UDim2.fromOffset(12, 28)
	hit.BackgroundTransparency = 1
	hit.Text = ""
	hit.AutoButtonColor = false
	hit.ZIndex = 6
	hit.Parent = row

	local bar = Instance.new("Frame")
	bar.Size = UDim2.new(1, 0, 0, 6)
	bar.Position = UDim2.new(0, 0, 0.5, -3)
	bar.BackgroundColor3 = Theme.TrackOff
	bar.BorderSizePixel = 0
	bar.ZIndex = 5
	bar.Parent = hit
	corner(bar, 0, 1)

	local fill = Instance.new("Frame")
	fill.Size = UDim2.fromScale(0.5, 1)
	fill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	fill.BorderSizePixel = 0
	fill.ZIndex = 6
	fill.Parent = bar
	corner(fill, 0, 1)

	local thumb = Instance.new("Frame")
	thumb.Size = UDim2.fromOffset(14, 14)
	thumb.Position = UDim2.new(0.5, -7, 0.5, -7)
	thumb.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	thumb.BorderSizePixel = 0
	thumb.ZIndex = 7
	thumb.Parent = bar
	corner(thumb, 0, 1)

	local function setVal(v)
		v = math.round(math.clamp(math.round(v / step) * step, minV, maxV) * 1000) / 1000
		State[key] = v
		local a = (v - minV) / math.max(0.0001, maxV - minV)
		fill.Size = UDim2.fromScale(a, 1)
		thumb.Position = UDim2.new(a, -7, 0.5, -7)
		valLbl.Text = (fmt and string.format(fmt, v) or tostring(v)) .. suffix
		if cb then cb(v) end
	end

	setVal(tonumber(State[key]) or minV)

	local dragInp = nil
	local function slideTo(x)
		local a = math.clamp((x - bar.AbsolutePosition.X) / math.max(1, bar.AbsoluteSize.X), 0, 1)
		setVal(minV + a * (maxV - minV))
	end

	hit.InputBegan:Connect(function(inp)
		if not dragInp and (inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch) then
			dragInp = inp
			slideTo(inp.Position.X)
		end
	end)
	track(UserInputService.InputChanged:Connect(function(inp)
		if not dragInp then return end
		if (dragInp.UserInputType == Enum.UserInputType.Touch and inp == dragInp)
			or (dragInp.UserInputType == Enum.UserInputType.MouseButton1 and inp.UserInputType == Enum.UserInputType.MouseMovement) then
			slideTo(inp.Position.X)
		end
	end))
	track(UserInputService.InputEnded:Connect(function(inp)
		if dragInp and inp == dragInp then
			dragInp = nil
		end
	end))
end

local function addSegmented(parent, order, text, key, opts, cb)
	local row = Instance.new("Frame")
	row.Name = "Seg_" .. key
	row.Size = UDim2.new(1, 0, 0, 58)
	row.BackgroundColor3 = Theme.Row
	row.BackgroundTransparency = 0.14
	row.BorderSizePixel = 0
	row.LayoutOrder = order
	row.ZIndex = 4
	row.Parent = parent
	corner(row, 9, 0)
	stroke(row, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -28, 0, 16)
	lbl.Position = UDim2.fromOffset(14, 6)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = Theme.Muted
	lbl.Font = fSemi
	lbl.TextSize = 12
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.ZIndex = 5
	lbl.Parent = row

	local trk = Instance.new("Frame")
	trk.Size = UDim2.new(1, -28, 0, 28)
	trk.Position = UDim2.fromOffset(14, 24)
	trk.BackgroundColor3 = Theme.Well
	trk.BackgroundTransparency = 0.2
	trk.BorderSizePixel = 0
	trk.ZIndex = 5
	trk.Parent = row
	corner(trk, 7, 0)

	local n = #opts
	local pill = Instance.new("Frame")
	pill.Size = UDim2.new(1 / n, -4, 1, -4)
	pill.Position = UDim2.fromOffset(2, 2)
	pill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	pill.BorderSizePixel = 0
	pill.ZIndex = 6
	pill.Parent = trk
	corner(pill, 5, 0)

	local btns = {}
	local function pick(idx, snap)
		State[key] = opts[idx]
		local pos = UDim2.new((idx - 1) / n, 2, 0, 2)
		if snap then pill.Position = pos else tw(pill, 0.16, { Position = pos }) end
		for i, b in ipairs(btns) do
			b.TextColor3 = (i == idx) and Color3.fromRGB(10, 10, 12) or Theme.Dim
		end
	end

	local startIdx = 1
	for i, opt in ipairs(opts) do
		if opt == State[key] then startIdx = i end
		local b = Instance.new("TextButton")
		b.Size = UDim2.new(1 / n, 0, 1, 0)
		b.Position = UDim2.fromScale((i - 1) / n, 0)
		b.BackgroundTransparency = 1
		b.Text = opt
		b.TextColor3 = Theme.Dim
		b.Font = fSemi
		b.TextSize = 12
		b.AutoButtonColor = false
		b.ZIndex = 7
		b.Parent = trk
		table.insert(btns, b)
		b.MouseButton1Click:Connect(function()
			pick(i, false)
			if cb then cb(opt) end
		end)
	end
	pick(startIdx, true)
end

local function addCycleRow(parent, order, text, key, opts, cb)
	local row = Instance.new("Frame")
	row.Name = "Cycle_" .. key
	row.Size = UDim2.new(1, 0, 0, 44)
	row.BackgroundColor3 = Theme.Row
	row.BackgroundTransparency = 0.14
	row.BorderSizePixel = 0
	row.LayoutOrder = order
	row.ZIndex = 4
	row.Parent = parent
	corner(row, 9, 0)
	stroke(row, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -184, 1, 0)
	lbl.Position = UDim2.fromOffset(14, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = Theme.Text
	lbl.Font = fSemi
	lbl.TextSize = 13
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.ZIndex = 5
	lbl.Parent = row

	local box = Instance.new("Frame")
	box.Size = UDim2.fromOffset(160, 28)
	box.Position = UDim2.new(1, -172, 0.5, -14)
	box.BackgroundColor3 = Theme.Well
	box.BackgroundTransparency = 0.2
	box.BorderSizePixel = 0
	box.ZIndex = 5
	box.Parent = row
	corner(box, 7, 0)
	stroke(box, Color3.fromRGB(255, 255, 255), 1, 0.72)

	local prevB = Instance.new("TextButton")
	prevB.Size = UDim2.fromOffset(26, 28)
	prevB.BackgroundTransparency = 1
	prevB.Text = "<"
	prevB.TextColor3 = Theme.Muted
	prevB.Font = fBold
	prevB.TextSize = 13
	prevB.AutoButtonColor = false
	prevB.ZIndex = 6
	prevB.Parent = box

	local nextB = Instance.new("TextButton")
	nextB.Size = UDim2.fromOffset(26, 28)
	nextB.Position = UDim2.new(1, -26, 0, 0)
	nextB.BackgroundTransparency = 1
	nextB.Text = ">"
	nextB.TextColor3 = Theme.Muted
	nextB.Font = fBold
	nextB.TextSize = 13
	nextB.AutoButtonColor = false
	nextB.ZIndex = 6
	nextB.Parent = box

	local valB = Instance.new("TextButton")
	valB.Size = UDim2.new(1, -52, 1, 0)
	valB.Position = UDim2.fromOffset(26, 0)
	valB.BackgroundTransparency = 1
	valB.Text = tostring(State[key] or opts[1])
	valB.TextColor3 = Color3.fromRGB(255, 255, 255)
	valB.Font = fSemi
	valB.TextSize = 12
	valB.AutoButtonColor = false
	valB.ZIndex = 6
	valB.Parent = box

	local cur = 1
	for i, o in ipairs(opts) do
		if o == State[key] then cur = i break end
	end

	local function setIdx(idx, fire)
		cur = ((idx - 1) % #opts) + 1
		local opt = opts[cur]
		State[key] = opt
		valB.Text = opt
		valB.TextColor3 = (opt == "Sell All") and Color3.fromRGB(255, 195, 120) or Color3.fromRGB(255, 255, 255)
		if fire and cb then cb(opt) end
	end

	setIdx(cur, false)
	prevB.MouseButton1Click:Connect(function() setIdx(cur - 1, true) end)
	nextB.MouseButton1Click:Connect(function() setIdx(cur + 1, true) end)
	valB.MouseButton1Click:Connect(function() setIdx(cur + 1, true) end)
end

local function req(m)
	if not m or not m:IsA("ModuleScript") then return nil end
	local ok, res = pcall(require, m)
	return ok and res or nil
end

local shared = rs:FindFirstChild("Shared")
local cfgDir = rs:FindFirstChild("Config")

local Remotes = req(shared and shared:FindFirstChild("Remotes"))
local ThrowMeterMath = req(shared and shared:FindFirstChild("ThrowMeterMath"))
local BalanceCurve = req(shared and shared:FindFirstChild("BalanceCurve"))
local LevelConfig = req(cfgDir and cfgDir:FindFirstChild("LevelConfig"))
local AreasConfig = req(cfgDir and cfgDir:FindFirstChild("AreasConfig"))
local GameConfig = req(cfgDir and cfgDir:FindFirstChild("GameConfig"))
local IconImages = req(cfgDir and cfgDir:FindFirstChild("IconImages"))
local AnimalEconomy = req(cfgDir and cfgDir:FindFirstChild("AnimalEconomy"))
local RarityConfig = req(cfgDir and cfgDir:FindFirstChild("RarityConfig"))
local FoodsConfig = req(cfgDir and cfgDir:FindFirstChild("FoodsConfig"))
local StandsConfig = req(cfgDir and cfgDir:FindFirstChild("StandsConfig"))
local FenceConfig = req(cfgDir and cfgDir:FindFirstChild("FenceConfig"))
local IndexRewardsConfig = req(cfgDir and cfgDir:FindFirstChild("IndexRewardsConfig"))
local DeepFreezeConfig = req(cfgDir and cfgDir:FindFirstChild("DeepFreezeConfig"))
local DeepFreezeShared = req(shared and shared:FindFirstChild("DeepFreeze"))
local AdventConfig = req(cfgDir and cfgDir:FindFirstChild("AdventConfig"))
local IceMonsterConfig = req(cfgDir and cfgDir:FindFirstChild("IceMonsterConfig"))

local DataCtrl = req(controllers:FindFirstChild("DataController"))
local ClientState = req(controllers:FindFirstChild("ClientState"))
local ThrowCtrl = req(controllers:FindFirstChild("ThrowController"))
local ThrowMeter = req(controllers:FindFirstChild("ThrowMeter"))
local TrainCtrl = req(controllers:FindFirstChild("TrainingController"))
local IndexCtrl = req(controllers:FindFirstChild("IndexRewardsController"))
local AfkCtrl = req(controllers:FindFirstChild("AFKRejoin"))
local origAfkIdle = (GameConfig and GameConfig.AFKRejoin and GameConfig.AFKRejoin.IdleSeconds) or 1080

local halfPeriod = (ThrowMeterMath and type(ThrowMeterMath.HalfPeriod) == "function") and ThrowMeterMath.HalfPeriod() or 1.0858

local function syncPerfect()
	if ThrowMeter then
		ThrowMeter.TestAutoTap = State.AlwaysPerfect and halfPeriod or nil
	end
end

local lastPow, powSeq = nil, 0

local function getNextMissingFreezeZone(maxP)
	if not (DeepFreezeConfig and AreasConfig and DataCtrl and LevelConfig) then return nil, nil end
	local df = DataCtrl:Get("DeepFreeze")
	local pieces = type(df) == "table" and df.Pieces or {}
	local parts = DeepFreezeConfig.PieceParts or {}
	for _, zKey in ipairs(DeepFreezeConfig.Zones or {}) do
		local partKey = parts[zKey]
		local st = nil
		if partKey then
			if DeepFreezeShared and type(DeepFreezeShared.PieceState) == "function" then
				st = DeepFreezeShared.PieceState(df or {}, partKey)
			else
				st = pieces[partKey]
			end
		end
		if not st then
			local area = AreasConfig.ByKey and AreasConfig.ByKey[zKey]
			if area then
				local sDist = area.StartDistance or 0
				local pStart = LevelConfig.ThrowPowerForLevel(LevelConfig.LevelForDistance(sDist))
				if not maxP or maxP >= pStart then
					return zKey, area
				end
			end
		end
	end
	return nil, nil
end

local function getPowerVal()
	if not (DataCtrl and LevelConfig) then return 0 end
	local lvl = DataCtrl:Get("Level") or 1
	local maxP = LevelConfig.ThrowPowerForLevel(lvl)
	local minP = math.min(LevelConfig.MinThrowPower, maxP)

	if State.AutoFreezeZones then
		local _, area = getNextMissingFreezeZone(maxP)
		if area then
			local mid = (area.StartDistance or 0) + (area.Length or 168) * 0.5
			local want = LevelConfig.ThrowPowerForLevel(LevelConfig.LevelForDistance(mid))
			want = math.clamp(want, minP, maxP)
			return (want >= maxP) and 0 or want
		end
	end

	if State.Target == "Nearest" then return minP end
	if State.Target == "Rarest" or State.ThrowPower >= 100 then return 0 end

	local a = math.clamp(State.ThrowPower / 100, 0, 1)
	local val = math.floor(minP + a * (maxP - minP) + 0.5)
	return (val >= maxP) and 0 or val
end

local function pushPower(now)
	if not Remotes then return end
	local want = getPowerVal()
	if want == lastPow then return end

	if now then
		lastPow = want
		local ok, res = pcall(Remotes.Invoke, "Player_SetThrowPower", want)
		if not (ok and type(res) == "table" and res.Ok) then lastPow = nil end
		return
	end

	powSeq += 1
	local seq = powSeq
	task.delay(0.12, function()
		if not alive or seq ~= powSeq then return end
		local d = getPowerVal()
		if d == lastPow then return end
		lastPow = d
		local ok, res = pcall(Remotes.Invoke, "Player_SetThrowPower", d)
		if not (ok and type(res) == "table" and res.Ok) then lastPow = nil end
	end)
end

local function getLineCF(inside)
	local sa = workspace:FindFirstChild("StarterArea")
	local cl = sa and sa:FindFirstChild("CrossLine")
	local z = cl and cl.Position.Z or (sa and (sa.Position.Z + sa.Size.Z * 0.5) or -40)
	local y = sa and (sa.Position.Y + sa.Size.Y * 0.5 + 3.2) or 5.5
	local x = sa and sa.Position.X or 0
	local tz = inside and (z - 2.0) or (z + 1.5)
	return CFrame.lookAt(Vector3.new(x, y, tz), Vector3.new(x, y, tz - 10))
end

local function getTrainCF()
	local idx = lp:GetAttribute("PlotIndex")
	local plot = idx and workspace:FindFirstChild("Plots") and workspace.Plots:FindFirstChild(tostring(idx))
	if not (plot and plot:IsA("BasePart")) then return nil end
	local off = GameConfig and GameConfig.Plot and GameConfig.Plot.TrainingSpotOffset or Vector3.new(-16, 0.5, -30.5)
	return CFrame.new(plot.Position + off + Vector3.new(0, 3.0, 0))
end

local function waitWhile(sec, keepFn)
	local tEnd = os.clock() + sec
	while alive and keepFn() and os.clock() < tEnd do
		task.wait(math.min(0.08, tEnd - os.clock()))
	end
	return alive and keepFn()
end

local function exactWait(sec, keepFn)
	if sec <= 0 then return alive and keepFn() end
	local t0 = os.clock()
	if sec > 0.04 and not waitWhile(sec - 0.03, keepFn) then return false end
	while alive and keepFn() and (os.clock() - t0) < sec do
		RunService.Heartbeat:Wait()
	end
	return alive and keepFn()
end

local phase = "Throw"
local phaseStart, phaseDur = os.clock(), State.TrainTime
local phaseCatches = 0
local cycleCount, throwCount = 0, 0
local remoteThrowing, remoteTraining = false, false

local function onCatch()
	throwCount += 1
	if State.AutoCycle and phase == "Throw" then
		phaseCatches += 1
	end
end

if ThrowCtrl and ThrowCtrl.Finished then
	track(ThrowCtrl.Finished:Connect(onCatch))
end

local function shouldThrow()
	if State.AutoCycle then return phase == "Throw" and phaseCatches < State.ThrowCatches end
	return State.AutoThrow
end

local function shouldTrain()
	if State.AutoCycle then return phase == "Train" end
	return State.AutoTrain
end

local function stopTrain()
	local running = TrainCtrl and type(TrainCtrl.IsRunning) == "function" and TrainCtrl.IsRunning()
	if remoteTraining or lp:GetAttribute("Training") == true or running then
		remoteTraining = false
		if TrainCtrl and type(TrainCtrl.Stop) == "function" and running then
			pcall(TrainCtrl.Stop)
		elseif Remotes then
			pcall(Remotes.Invoke, "Training_Stop")
		end
	end
end

local function doThrow(keepFn)
	if not (Remotes and ThrowCtrl) then task.wait(0.3) return end

	if ClientState and ClientState.Busy then task.wait(0.2) return end
	if lp:GetAttribute("Training") == true then
		stopTrain()
		task.wait(0.2)
		return
	end

	local readyAt = lp:GetAttribute("ThrowReadyAt")
	if type(readyAt) == "number" then
		local rem = readyAt - workspace:GetServerTimeNow()
		if rem > 0.02 and not waitWhile(rem + 0.01, keepFn) then return end
	end

	local char = lp.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not (hrp and hum and hum.Health > 0) then task.wait(0.3) return end

	pushPower(true)
	syncPerfect()

	if State.InstantThrow then
		local lineCF = getLineCF(false)
		if (hrp.Position - lineCF.Position).Magnitude > 10 then
			hrp.AssemblyLinearVelocity = Vector3.zero
			hrp.CFrame = lineCF
			task.wait(0.25)
			if not alive or not keepFn() then return end
		end

		local okS, res = pcall(Remotes.Invoke, "Throw_Start")
		if not (okS and type(res) == "table" and res.Ok) then
			if type(res) == "table" and res.Reason == "TooFar" then
				hrp.AssemblyLinearVelocity = Vector3.zero
				hrp.CFrame = lineCF
				task.wait(0.25)
			else
				task.wait(0.2)
			end
			return
		end

		remoteThrowing = true
		pcall(function() Remotes.Event("Throw_MeterStarted"):FireServer() end)

		local meter = 0
		if State.AlwaysPerfect then
			if not exactWait(halfPeriod, keepFn) then
				pcall(Remotes.Invoke, "Throw_Cancel", "Aborted")
				remoteThrowing = false
				return
			end
			meter = 1.0
		end

		local okR, rRes = pcall(Remotes.Invoke, "Throw_Resolve", meter)
		if okR and type(rRes) == "table" and rRes.Ok then
			pcall(function() Remotes.Event("Throw_Revealed"):FireServer() end)
			pcall(Remotes.Invoke, "Throw_Complete")
			onCatch()
		else
			pcall(Remotes.Invoke, "Throw_Cancel", "ResolveFailed")
		end
		remoteThrowing = false

		if State.ThrowDelay > 0 then waitWhile(State.ThrowDelay, keepFn) end
	else
		local lineCF = getLineCF(false)
		if (hrp.Position - lineCF.Position).Magnitude > 10 then
			hrp.AssemblyLinearVelocity = Vector3.zero
			hrp.CFrame = lineCF
			task.wait(0.15)
		end

		if type(ThrowCtrl.Start) == "function" then
			task.spawn(ThrowCtrl.Start)
		else
			hrp.CFrame = getLineCF(true)
		end

		local deadline = os.clock() + 20
		task.wait(0.2)
		while alive and keepFn() and ClientState and ClientState.Busy == "Throw" and os.clock() < deadline do
			task.wait(0.15)
		end
		if not (ThrowCtrl and ThrowCtrl.Finished) then
			onCatch()
		end
		if State.ThrowDelay > 0 then waitWhile(State.ThrowDelay, keepFn) end
	end
end

local PageThrow = makeTab("Throw", "Throw")
addToggle(PageThrow, 1, "Auto Throw", "AutoThrow")
addToggle(PageThrow, 2, "Instant Throw", "InstantThrow", saveCfg)
addToggle(PageThrow, 3, "Always Perfect", "AlwaysPerfect", function()
	syncPerfect()
	saveCfg()
end)
addSegmented(PageThrow, 4, "Target", "Target", { "Nearest", "Rarest", "Manual" }, function()
	pushPower(false)
	saveCfg()
end)
addSlider(PageThrow, 5, "Throw Delay", "ThrowDelay", 0.0, 2.0, 0.05, "s", "%.2f", saveCfg)
addSlider(PageThrow, 6, "Throw Power", "ThrowPower", 50, 100, 1, "%", "%d", function()
	pushPower(false)
	saveCfg()
end)

local PageFarm = makeTab("Farm", "Farm")
addToggle(PageFarm, 1, "Auto Train", "AutoTrain", function(on)
	if not on and not State.AutoCycle then stopTrain() end
end)
addToggle(PageFarm, 2, "Auto Cycle", "AutoCycle", function(on)
	if on then
		local stand = DataCtrl and (DataCtrl:Get("Stand") or 0) or 0
		phase = (stand >= 1) and "Train" or "Throw"
		phaseStart = os.clock()
		phaseDur = State.TrainTime
		phaseCatches = 0
		cycleCount = 0
	else
		stopTrain()
	end
end)
addToggle(PageFarm, 3, "Auto Claim", "AutoClaim", saveCfg)

local oldIdled = {}
local function resetGameIdle()
	if AfkCtrl and type(AfkCtrl.IdleSeconds) == "function" and debug and type(debug.setupvalue) == "function" then
		pcall(debug.setupvalue, AfkCtrl.IdleSeconds, 1, os.clock())
	end
end

local function onIdled()
	if not alive or not State.AntiAfk then return end
	resetGameIdle()
	pcall(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end)
end

local function setAntiAfk(on)
	if on then
		if GameConfig and GameConfig.AFKRejoin and not table.isfrozen(GameConfig.AFKRejoin) then
			GameConfig.AFKRejoin.IdleSeconds = math.huge
		end
		resetGameIdle()
		local gc = getconnections or get_signal_cons
		if not gc then return end
		pcall(function()
			for _, c in pairs(gc(lp.Idled)) do
				if c.Function ~= onIdled then
					if c.Disable then
						c:Disable()
						table.insert(oldIdled, c)
					elseif c.Disconnect then
						c:Disconnect()
					end
				end
			end
		end)
	else
		resetGameIdle()
		if GameConfig and GameConfig.AFKRejoin and not table.isfrozen(GameConfig.AFKRejoin) then
			GameConfig.AFKRejoin.IdleSeconds = origAfkIdle
		end
		for _, c in pairs(oldIdled) do
			pcall(function() if c.Enable then c:Enable() end end)
		end
		table.clear(oldIdled)
	end
end

addToggle(PageFarm, 4, "Anti-AFK", "AntiAfk", function(on)
	setAntiAfk(on)
	saveCfg()
end)
addSlider(PageFarm, 5, "Train Time", "TrainTime", 5, 120, 5, "s", "%d", saveCfg)
addSlider(PageFarm, 6, "Throw Catches", "ThrowCatches", 1, 25, 1, "", "%d", saveCfg)

local PagePlot = makeTab("Plot", "Plot")
addToggle(PagePlot, 1, "Auto Equip Best", "AutoEquipBest")
addToggle(PagePlot, 2, "Auto Sell", "AutoSell")
addToggle(PagePlot, 3, "Keep Mutated", "KeepMutated", saveCfg)
addCycleRow(PagePlot, 4, "Keep Rarity", "KeepRarity", {
	"Sell All", "Uncommon", "Rare", "Epic", "Legendary", "Mythic",
	"Secret", "Divine", "Celestial", "Eternal", "Cosmic", "Supreme", "Sovereign",
}, saveCfg)
addToggle(PagePlot, 5, "Auto Buy Food", "AutoBuyFood")
addToggle(PagePlot, 6, "Auto Upgrade Stand", "AutoUpStand")
addToggle(PagePlot, 7, "Auto Upgrade Fence", "AutoUpFence")

local PageAreas = makeTab("Areas", "Areas")

;(function()
	local areaList = (AreasConfig and AreasConfig.List) or {}
	local curAreaIdx = 1
	local curAnimIdx = 1
	local curAnimals = {}

	local function fmtNum(n)
		n = tonumber(n) or 0
		local abs = math.abs(n)
		local units = {
			{ 1e69, "Dvg" }, { 1e66, "Uvg" }, { 1e63, "Vg" }, { 1e60, "Nod" },
			{ 1e57, "Ocd" }, { 1e54, "Spd" }, { 1e51, "Sxd" }, { 1e48, "Qid" },
			{ 1e45, "Qad" }, { 1e42, "Td" }, { 1e39, "Dd" }, { 1e36, "Ud" },
			{ 1e33, "Dc" }, { 1e30, "No" }, { 1e27, "Oc" }, { 1e24, "Sp" },
			{ 1e21, "Sx" }, { 1e18, "Qi" }, { 1e15, "Qd" }, { 1e12, "T" },
			{ 1e9, "B" }, { 1e6, "M" }, { 1e3, "K" },
		}
		for _, u in ipairs(units) do
			if abs >= u[1] then
				return string.format("%.2f%s", n / u[1], u[2]):gsub("%.00", "")
			end
		end
		return tostring(math.floor(n + 0.5))
	end

	local function powerForDist(d)
		if not LevelConfig then return 0, 1 end
		local lv = LevelConfig.LevelForDistance(d)
		return LevelConfig.ThrowPowerForLevel(lv), lv
	end

	if #areaList > 0 and DataCtrl and LevelConfig then
		local myPow = LevelConfig.ThrowPowerForLevel(DataCtrl:Get("Level") or 1)
		for i, a in ipairs(areaList) do
			local pStart = powerForDist(a.StartDistance or 0)
			if myPow >= pStart then curAreaIdx = i end
		end
	end

	local AreaBar = Instance.new("Frame")
	AreaBar.Name = "AreaBar"
	AreaBar.Size = UDim2.new(1, 0, 0, 42)
	AreaBar.BackgroundColor3 = Theme.Row
	AreaBar.BackgroundTransparency = 0.14
	AreaBar.BorderSizePixel = 0
	AreaBar.LayoutOrder = 1
	AreaBar.ZIndex = 4
	AreaBar.Parent = PageAreas
	corner(AreaBar, 9, 0)
	stroke(AreaBar, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local PrevArea = Instance.new("TextButton")
	PrevArea.Size = UDim2.fromOffset(34, 42)
	PrevArea.BackgroundTransparency = 1
	PrevArea.Text = "<"
	PrevArea.TextColor3 = Theme.Muted
	PrevArea.Font = fBold
	PrevArea.TextSize = 15
	PrevArea.AutoButtonColor = false
	PrevArea.ZIndex = 5
	PrevArea.Parent = AreaBar

	local NextArea = Instance.new("TextButton")
	NextArea.Size = UDim2.fromOffset(34, 42)
	NextArea.Position = UDim2.new(1, -34, 0, 0)
	NextArea.BackgroundTransparency = 1
	NextArea.Text = ">"
	NextArea.TextColor3 = Theme.Muted
	NextArea.Font = fBold
	NextArea.TextSize = 15
	NextArea.AutoButtonColor = false
	NextArea.ZIndex = 5
	NextArea.Parent = AreaBar

	local AreaTitle = Instance.new("TextButton")
	AreaTitle.Size = UDim2.new(1, -68, 1, 0)
	AreaTitle.Position = UDim2.fromOffset(34, 0)
	AreaTitle.BackgroundTransparency = 1
	AreaTitle.Text = "Forest (1/20)"
	AreaTitle.TextColor3 = Theme.Text
	AreaTitle.Font = fBold
	AreaTitle.TextSize = 13
	AreaTitle.AutoButtonColor = false
	AreaTitle.ZIndex = 5
	AreaTitle.Parent = AreaBar

	local StatsCard = Instance.new("Frame")
	StatsCard.Name = "AreaStatsCard"
	StatsCard.Size = UDim2.new(1, 0, 0, 62)
	StatsCard.BackgroundColor3 = Theme.Row
	StatsCard.BackgroundTransparency = 0.14
	StatsCard.BorderSizePixel = 0
	StatsCard.LayoutOrder = 2
	StatsCard.ZIndex = 4
	StatsCard.Parent = PageAreas
	corner(StatsCard, 9, 0)
	stroke(StatsCard, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local AreaPowLbl = Instance.new("TextLabel")
	AreaPowLbl.Size = UDim2.new(1, -110, 0, 22)
	AreaPowLbl.Position = UDim2.fromOffset(12, 8)
	AreaPowLbl.BackgroundTransparency = 1
	AreaPowLbl.Text = "Power: 18 - 173"
	AreaPowLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	AreaPowLbl.Font = fMono
	AreaPowLbl.TextSize = 13
	AreaPowLbl.TextXAlignment = Enum.TextXAlignment.Left
	AreaPowLbl.ZIndex = 5
	AreaPowLbl.Parent = StatsCard

	local AreaMetaLbl = Instance.new("TextLabel")
	AreaMetaLbl.Size = UDim2.new(1, -24, 0, 18)
	AreaMetaLbl.Position = UDim2.fromOffset(12, 34)
	AreaMetaLbl.BackgroundTransparency = 1
	AreaMetaLbl.Text = "Min Level: 1  |  Distance: 5m - 173m"
	AreaMetaLbl.TextColor3 = Theme.Muted
	AreaMetaLbl.Font = fSemi
	AreaMetaLbl.TextSize = 11
	AreaMetaLbl.TextXAlignment = Enum.TextXAlignment.Left
	AreaMetaLbl.ZIndex = 5
	AreaMetaLbl.Parent = StatsCard

	local ReachBadge = Instance.new("TextLabel")
	ReachBadge.Size = UDim2.fromOffset(88, 22)
	ReachBadge.Position = UDim2.new(1, -98, 0, 8)
	ReachBadge.BackgroundColor3 = Theme.Well
	ReachBadge.BackgroundTransparency = 0.2
	ReachBadge.Text = "Unlocked"
	ReachBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
	ReachBadge.Font = fMono
	ReachBadge.TextSize = 10
	ReachBadge.ZIndex = 5
	ReachBadge.Parent = StatsCard
	corner(ReachBadge, 6, 0)

	local AnimCard = Instance.new("Frame")
	AnimCard.Name = "AnimalCard"
	AnimCard.Size = UDim2.new(1, 0, 0, 188)
	AnimCard.BackgroundColor3 = Theme.Row
	AnimCard.BackgroundTransparency = 0.14
	AnimCard.BorderSizePixel = 0
	AnimCard.LayoutOrder = 3
	AnimCard.ZIndex = 4
	AnimCard.Parent = PageAreas
	corner(AnimCard, 9, 0)
	stroke(AnimCard, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local Vpf = Instance.new("Frame")
	Vpf.Name = "AnimalPreviewBox"
	Vpf.Size = UDim2.fromOffset(162, 162)
	Vpf.Position = UDim2.fromOffset(12, 13)
	Vpf.BackgroundColor3 = Theme.Well
	Vpf.BackgroundTransparency = 0.15
	Vpf.BorderSizePixel = 0
	Vpf.ZIndex = 5
	Vpf.Parent = AnimCard
	corner(Vpf, 9, 0)
	local VpfStroke = stroke(Vpf, Color3.fromRGB(255, 255, 255), 1.2, 0.72)

	local AnimImg = Instance.new("ImageLabel")
	AnimImg.Name = "AnimalIcon"
	AnimImg.Size = UDim2.new(1, -12, 1, -12)
	AnimImg.Position = UDim2.fromOffset(6, 6)
	AnimImg.BackgroundTransparency = 1
	AnimImg.Image = ""
	AnimImg.ScaleType = Enum.ScaleType.Fit
	AnimImg.ZIndex = 6
	AnimImg.Parent = Vpf

	local AnimNameLbl = Instance.new("TextLabel")
	AnimNameLbl.Size = UDim2.new(1, -196, 0, 22)
	AnimNameLbl.Position = UDim2.fromOffset(186, 14)
	AnimNameLbl.BackgroundTransparency = 1
	AnimNameLbl.Text = "Snail"
	AnimNameLbl.TextColor3 = Theme.Text
	AnimNameLbl.Font = fBold
	AnimNameLbl.TextSize = 15
	AnimNameLbl.TextXAlignment = Enum.TextXAlignment.Left
	AnimNameLbl.TextTruncate = Enum.TextTruncate.AtEnd
	AnimNameLbl.ZIndex = 5
	AnimNameLbl.Parent = AnimCard

	local AnimRarLbl = Instance.new("TextLabel")
	AnimRarLbl.Size = UDim2.new(1, -196, 0, 18)
	AnimRarLbl.Position = UDim2.fromOffset(186, 37)
	AnimRarLbl.BackgroundTransparency = 1
	AnimRarLbl.Text = "Common"
	AnimRarLbl.TextColor3 = Theme.Muted
	AnimRarLbl.Font = fSemi
	AnimRarLbl.TextSize = 12
	AnimRarLbl.TextXAlignment = Enum.TextXAlignment.Left
	AnimRarLbl.ZIndex = 5
	AnimRarLbl.Parent = AnimCard

	local AnimPowLbl = Instance.new("TextLabel")
	AnimPowLbl.Size = UDim2.new(1, -196, 0, 20)
	AnimPowLbl.Position = UDim2.fromOffset(186, 66)
	AnimPowLbl.BackgroundTransparency = 1
	AnimPowLbl.Text = "Power: ~28"
	AnimPowLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	AnimPowLbl.Font = fMono
	AnimPowLbl.TextSize = 12
	AnimPowLbl.TextXAlignment = Enum.TextXAlignment.Left
	AnimPowLbl.ZIndex = 5
	AnimPowLbl.Parent = AnimCard

	local AnimLvlLbl = Instance.new("TextLabel")
	AnimLvlLbl.Size = UDim2.new(1, -196, 0, 18)
	AnimLvlLbl.Position = UDim2.fromOffset(186, 88)
	AnimLvlLbl.BackgroundTransparency = 1
	AnimLvlLbl.Text = "Est. Level: 3"
	AnimLvlLbl.TextColor3 = Theme.Muted
	AnimLvlLbl.Font = fMono
	AnimLvlLbl.TextSize = 11
	AnimLvlLbl.TextXAlignment = Enum.TextXAlignment.Left
	AnimLvlLbl.ZIndex = 5
	AnimLvlLbl.Parent = AnimCard

	local AnimIncLbl = Instance.new("TextLabel")
	AnimIncLbl.Size = UDim2.new(1, -196, 0, 18)
	AnimIncLbl.Position = UDim2.fromOffset(186, 108)
	AnimIncLbl.BackgroundTransparency = 1
	AnimIncLbl.Text = "Income: $1/s"
	AnimIncLbl.TextColor3 = Color3.fromRGB(220, 220, 226)
	AnimIncLbl.Font = fMono
	AnimIncLbl.TextSize = 11
	AnimIncLbl.TextXAlignment = Enum.TextXAlignment.Left
	AnimIncLbl.ZIndex = 5
	AnimIncLbl.Parent = AnimCard

	local AnimNav = Instance.new("Frame")
	AnimNav.Size = UDim2.new(1, -198, 0, 30)
	AnimNav.Position = UDim2.fromOffset(186, 144)
	AnimNav.BackgroundColor3 = Theme.Well
	AnimNav.BackgroundTransparency = 0.2
	AnimNav.BorderSizePixel = 0
	AnimNav.ZIndex = 5
	AnimNav.Parent = AnimCard
	corner(AnimNav, 7, 0)
	stroke(AnimNav, Color3.fromRGB(255, 255, 255), 1, 0.72)

	local PrevAnim = Instance.new("TextButton")
	PrevAnim.Size = UDim2.fromOffset(32, 30)
	PrevAnim.BackgroundTransparency = 1
	PrevAnim.Text = "<"
	PrevAnim.TextColor3 = Theme.Muted
	PrevAnim.Font = fBold
	PrevAnim.TextSize = 14
	PrevAnim.AutoButtonColor = false
	PrevAnim.ZIndex = 6
	PrevAnim.Parent = AnimNav

	local NextAnim = Instance.new("TextButton")
	NextAnim.Size = UDim2.fromOffset(32, 30)
	NextAnim.Position = UDim2.new(1, -32, 0, 0)
	NextAnim.BackgroundTransparency = 1
	NextAnim.Text = ">"
	NextAnim.TextColor3 = Theme.Muted
	NextAnim.Font = fBold
	NextAnim.TextSize = 14
	NextAnim.AutoButtonColor = false
	NextAnim.ZIndex = 6
	NextAnim.Parent = AnimNav

	local AnimCountLbl = Instance.new("TextLabel")
	AnimCountLbl.Size = UDim2.new(1, -64, 1, 0)
	AnimCountLbl.Position = UDim2.fromOffset(32, 0)
	AnimCountLbl.BackgroundTransparency = 1
	AnimCountLbl.Text = "1 / 8"
	AnimCountLbl.TextColor3 = Theme.Text
	AnimCountLbl.Font = fMono
	AnimCountLbl.TextSize = 11
	AnimCountLbl.ZIndex = 6
	AnimCountLbl.Parent = AnimNav

	local function load3D(modelName, rarCol)
		local id = modelName and IconImages and IconImages.Animals and IconImages.Animals[modelName]
		if id then
			AnimImg.Image = "rbxassetid://" .. string.format("%.0f", tonumber(id) or 0)
		else
			AnimImg.Image = ""
		end
		VpfStroke.Color = rarCol or Color3.fromRGB(255, 255, 255)
	end

	local function renderAnimal()
		local area = areaList[curAreaIdx]
		if not area or #curAnimals == 0 then
			AnimNameLbl.Text = "No animals"
			AnimCountLbl.Text = "0 / 0"
			load3D(nil)
			return
		end
		curAnimIdx = ((curAnimIdx - 1) % #curAnimals) + 1
		local entry = curAnimals[curAnimIdx]
		local mName = entry.ModelName or entry.Name
		local econ = AnimalEconomy and AnimalEconomy.Get and AnimalEconomy.Get(mName)
		local rarName = (econ and econ.Rarity) or "Common"
		local rarInfo = RarityConfig and RarityConfig.ByName and RarityConfig.ByName[rarName]

		AnimNameLbl.Text = entry.Name or mName
		AnimRarLbl.Text = rarName
		AnimRarLbl.TextColor3 = (rarInfo and rarInfo.Color) or Theme.Muted

		local rank = (econ and tonumber(econ.Rank)) or curAnimIdx
		local estDist = (area.StartDistance or 0) + ((rank - 0.5) / math.max(1, #curAnimals)) * (area.Length or 168)
		local estPow, estLv = powerForDist(estDist)
		AnimPowLbl.Text = "Power: ~" .. fmtNum(estPow)
		AnimLvlLbl.Text = "Est. Level: " .. tostring(estLv)
		AnimIncLbl.Text = "Income: $" .. fmtNum(econ and econ.Income or 0) .. "/s"
		AnimCountLbl.Text = string.format("%d / %d", curAnimIdx, #curAnimals)
		load3D(mName, rarInfo and rarInfo.Color)
	end

	local function renderArea()
		if #areaList == 0 then return end
		curAreaIdx = ((curAreaIdx - 1) % #areaList) + 1
		local area = areaList[curAreaIdx]
		local sDist = area.StartDistance or 0
		local eDist = sDist + (area.Length or 0)
		local pStart, lvStart = powerForDist(sDist)
		local pEnd = powerForDist(eDist)

		AreaTitle.Text = string.format("%s (%d/%d)", area.Name or area.Key, curAreaIdx, #areaList)
		AreaPowLbl.Text = string.format("Power: %s - %s", fmtNum(pStart), fmtNum(pEnd))
		AreaMetaLbl.Text = string.format("Min Level: %d  |  Dist: %dm - %dm", lvStart, math.floor(sDist), math.floor(eDist))

		local myPow = (DataCtrl and LevelConfig) and LevelConfig.ThrowPowerForLevel(DataCtrl:Get("Level") or 1) or 0
		if myPow >= pStart then
			ReachBadge.Text = "Unlocked"
			ReachBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
		else
			ReachBadge.Text = "Need +" .. fmtNum(pStart - myPow)
			ReachBadge.TextColor3 = Theme.Muted
		end

		curAnimals = {}
		if AnimalEconomy and type(AnimalEconomy.List) == "table" then
			for mName, info in pairs(AnimalEconomy.List) do
				if type(info) == "table" and info.Area == area.Key then
					table.insert(curAnimals, {
						ModelName = mName,
						Name = info.DisplayName or info.Name or mName,
						Rank = tonumber(info.Rank) or 999,
					})
				end
			end
			table.sort(curAnimals, function(a, b) return a.Rank < b.Rank end)
		end
		curAnimIdx = 1
		renderAnimal()
	end

	PrevArea.MouseButton1Click:Connect(function() curAreaIdx -= 1 renderArea() end)
	NextArea.MouseButton1Click:Connect(function() curAreaIdx += 1 renderArea() end)
	AreaTitle.MouseButton1Click:Connect(function() curAreaIdx += 1 renderArea() end)
	PrevAnim.MouseButton1Click:Connect(function() curAnimIdx -= 1 renderAnimal() end)
	NextAnim.MouseButton1Click:Connect(function() curAnimIdx += 1 renderAnimal() end)

	renderArea()
end)()

local PageEvents = makeTab("Events", "Events")

;(function()
	local EvCard = Instance.new("Frame")
	EvCard.Name = "DeepFreezeCard"
	EvCard.Size = UDim2.new(1, 0, 0, 74)
	EvCard.BackgroundColor3 = Theme.Row
	EvCard.BackgroundTransparency = 0.14
	EvCard.BorderSizePixel = 0
	EvCard.LayoutOrder = 1
	EvCard.ZIndex = 4
	EvCard.Parent = PageEvents
	corner(EvCard, 9, 0)
	stroke(EvCard, Color3.fromRGB(255, 255, 255), 1, 0.85)

	local EvTitle = Instance.new("TextLabel")
	EvTitle.Size = UDim2.new(1, -124, 0, 20)
	EvTitle.Position = UDim2.fromOffset(12, 8)
	EvTitle.BackgroundTransparency = 1
	EvTitle.Text = "Deep Freeze Event"
	EvTitle.TextColor3 = Theme.Text
	EvTitle.Font = fBold
	EvTitle.TextSize = 13
	EvTitle.TextXAlignment = Enum.TextXAlignment.Left
	EvTitle.ZIndex = 5
	EvTitle.Parent = EvCard

	local EvBadge = Instance.new("TextLabel")
	EvBadge.Size = UDim2.fromOffset(106, 20)
	EvBadge.Position = UDim2.new(1, -116, 0, 8)
	EvBadge.BackgroundColor3 = Theme.Well
	EvBadge.BackgroundTransparency = 0.2
	EvBadge.Text = "Frost --:--"
	EvBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
	EvBadge.Font = fMono
	EvBadge.TextSize = 10
	EvBadge.ZIndex = 5
	EvBadge.Parent = EvCard
	corner(EvBadge, 6, 0)

	local EvStatsLbl = Instance.new("TextLabel")
	EvStatsLbl.Size = UDim2.new(1, -24, 0, 18)
	EvStatsLbl.Position = UDim2.fromOffset(12, 32)
	EvStatsLbl.BackgroundTransparency = 1
	EvStatsLbl.Text = "Pieces: 0/16  |  Held: 0  |  Cubes: 0"
	EvStatsLbl.TextColor3 = Color3.fromRGB(255, 255, 255)
	EvStatsLbl.Font = fMono
	EvStatsLbl.TextSize = 11
	EvStatsLbl.TextXAlignment = Enum.TextXAlignment.Left
	EvStatsLbl.ZIndex = 5
	EvStatsLbl.Parent = EvCard

	local EvZoneLbl = Instance.new("TextLabel")
	EvZoneLbl.Size = UDim2.new(1, -24, 0, 16)
	EvZoneLbl.Position = UDim2.fromOffset(12, 52)
	EvZoneLbl.BackgroundTransparency = 1
	EvZoneLbl.Text = "Next Missing: --"
	EvZoneLbl.TextColor3 = Theme.Muted
	EvZoneLbl.Font = fSemi
	EvZoneLbl.TextSize = 11
	EvZoneLbl.TextXAlignment = Enum.TextXAlignment.Left
	EvZoneLbl.ZIndex = 5
	EvZoneLbl.Parent = EvCard

	addToggle(PageEvents, 2, "Auto Place Pieces", "AutoPlacePieces")
	addToggle(PageEvents, 3, "Auto Target Missing Zone", "AutoFreezeZones", function()
		pushPower(false)
	end)
	addToggle(PageEvents, 4, "Auto Advent Claim", "AutoAdvent")
	addToggle(PageEvents, 5, "Auto Ice Monster", "AutoIceMonster")

	local function refreshEventCard()
		local periodSec = ((DeepFreezeConfig and DeepFreezeConfig.PeriodMinutes) or 30) * 60
		local runSec = ((DeepFreezeConfig and DeepFreezeConfig.RunMinutes) or 5) * 60
		local tNow = workspace:GetServerTimeNow()
		local inPeriod = tNow % periodSec
		if inPeriod < runSec then
			local rem = math.max(0, math.floor(runSec - inPeriod))
			EvBadge.Text = string.format("FROST %d:%02d", math.floor(rem / 60), rem % 60)
			EvBadge.TextColor3 = Color3.fromRGB(255, 255, 255)
		else
			local rem = math.max(0, math.floor(periodSec - inPeriod))
			EvBadge.Text = string.format("Frost %d:%02d", math.floor(rem / 60), rem % 60)
			EvBadge.TextColor3 = Theme.Muted
		end

		local df = DataCtrl and DataCtrl:Get("DeepFreeze")
		local placed, held, total, cubes = 0, 0, 16, 0
		if type(df) == "table" then
			cubes = tonumber(df.Cubes) or 0
			if DeepFreezeShared and type(DeepFreezeShared.PlacedCount) == "function" then
				placed = DeepFreezeShared.PlacedCount(df)
				held = DeepFreezeShared.HeldCount(df)
				total = DeepFreezeShared.TotalPieces()
			end
		end
		EvStatsLbl.Text = string.format("Pieces: %d/%d  |  Held: %d  |  Cubes: %d", placed, total, held, cubes)

		local nextKey, nextArea = getNextMissingFreezeZone(nil)
		if nextArea then
			EvZoneLbl.Text = "Next Missing: " .. tostring(nextArea.Name or nextKey)
		else
			EvZoneLbl.Text = "Next Missing: All 16 Complete!"
		end
	end

	task.spawn(function()
		local joinedRun = nil
		local lastHitAt, lastCoinAt, lastNearAt = 0, 0, 0

		while alive do
			if MainFrame.Visible and curTab == "Events" then
				refreshEventCard()
			end

			if Remotes and DataCtrl then
				if State.AutoPlacePieces and DeepFreezeConfig then
					local df = DataCtrl:Get("DeepFreeze")
					if type(df) == "table" then
						local parts = DeepFreezeConfig.PieceParts or {}
						for _, zKey in ipairs(DeepFreezeConfig.Zones or {}) do
							if not alive or not State.AutoPlacePieces then break end
							local partKey = parts[zKey]
							if partKey then
								local isHeld = false
								if DeepFreezeShared and type(DeepFreezeShared.PieceState) == "function" then
									isHeld = DeepFreezeShared.PieceState(df, partKey) == DeepFreezeShared.HELD
								elseif type(df.Pieces) == "table" then
									isHeld = df.Pieces[partKey] == "Held"
								end
								if isHeld then
									pcall(Remotes.Invoke, "DeepFreeze_Action", "Place", partKey)
									task.wait(0.25)
								end
							end
						end
					end
				end

				if State.AutoAdvent and AdventConfig then
					local adv = DataCtrl:Get("Advent")
					local claimed = type(adv) == "table" and adv.Claimed or {}
					local today = (type(AdventConfig.Day) == "function" and AdventConfig.Day()) or 0
					if type(today) == "number" and today >= 1 then
						local maxDay = math.min(today, tonumber(AdventConfig.LastDay) or 25)
						for day = 1, maxDay do
							if not alive or not State.AutoAdvent then break end
							if claimed[day] ~= true and claimed[tostring(day)] ~= true then
								pcall(Remotes.Invoke, "Advent_Action", "Claim", day)
								task.wait(0.25)
							end
						end
					end
				end

				if State.AutoIceMonster then
					local sAttr = (IceMonsterConfig and IceMonsterConfig.MinigameStartAttribute) or "IceMonsterMinigameStart"
					local eAttr = (IceMonsterConfig and IceMonsterConfig.MinigameEndAttribute) or "IceMonsterMinigameEnd"
					local rAttr = (IceMonsterConfig and IceMonsterConfig.RunKeyAttribute) or "IceMonsterRun"
					local sAt = workspace:GetAttribute(sAttr)
					local eAt = workspace:GetAttribute(eAttr)
					local rKey = workspace:GetAttribute(rAttr)
					local nowS = workspace:GetServerTimeNow()
					if type(sAt) == "number" and type(eAt) == "number" and nowS >= sAt and nowS < eAt then
						if rKey ~= joinedRun then
							joinedRun = rKey
							pcall(Remotes.Invoke, "IceMonster_Join")
						end
						local t = os.clock()
						if (t - lastHitAt) >= 0.6 then
							lastHitAt = t
							pcall(Remotes.Invoke, "IceMonster_Hits", 4, workspace:GetServerTimeNow(), 1)
						end
						if (t - lastCoinAt) >= 0.85 then
							lastCoinAt = t
							pcall(Remotes.Invoke, "IceMonster_Coins", 5)
						end
						if (t - lastNearAt) >= 2.0 then
							lastNearAt = t
							pcall(Remotes.Invoke, "IceMonster_NearMiss", workspace:GetServerTimeNow())
						end
					end
				end
			end

			task.wait(State.AutoIceMonster and 0.35 or 1.0)
		end
	end)
end)()

local PageSettings = makeTab("Settings", "Settings")
addToggle(PageSettings, 1, "Auto Save Config", "AutoSave", function(on)
	if on then saveCfg() end
end)
addSlider(PageSettings, 2, "Background Transparency", "BgTransparency", 0, 70, 5, "%", "%d", function()
	updateAlpha()
	saveCfg()
end)
addToggle(PageSettings, 3, "Border Glow", "BorderGlow", function()
	updateGlow()
	saveCfg()
end)
addSlider(PageSettings, 4, "Glow Speed", "GlowSpeed", 30, 220, 10, "", "%d", saveCfg)
addToggle(PageSettings, 5, "Cooldown HUD", "CooldownHud", function()
	updateStatus()
	saveCfg()
end)
addSegmented(PageSettings, 6, "UI Scale", "ScaleLabel", { "85%", "100%", "115%", "130%" }, function(val)
	local map = { ["85%"] = 0.85, ["100%"] = 1.0, ["115%"] = 1.15, ["130%"] = 1.30 }
	State.UiScale = map[val] or 1.0
	local sc = getScale()
	tw(WinScale, 0.16, { Scale = sc })
	HudScale.Scale = math.clamp(sc, 0.62, 1.0)
	saveCfg()
end)

local KeyRow = Instance.new("Frame")
KeyRow.Name = "Keybind_ToggleKey"
KeyRow.Size = UDim2.new(1, 0, 0, 44)
KeyRow.BackgroundColor3 = Theme.Row
KeyRow.BackgroundTransparency = 0.14
KeyRow.BorderSizePixel = 0
KeyRow.LayoutOrder = 7
KeyRow.ZIndex = 4
KeyRow.Parent = PageSettings
corner(KeyRow, 9, 0)
stroke(KeyRow, Color3.fromRGB(255, 255, 255), 1, 0.85)

local KeyLbl = Instance.new("TextLabel")
KeyLbl.Size = UDim2.new(1, -130, 1, 0)
KeyLbl.Position = UDim2.fromOffset(14, 0)
KeyLbl.BackgroundTransparency = 1
KeyLbl.Text = "Toggle Key"
KeyLbl.TextColor3 = Theme.Text
KeyLbl.Font = fSemi
KeyLbl.TextSize = 13
KeyLbl.TextXAlignment = Enum.TextXAlignment.Left
KeyLbl.ZIndex = 5
KeyLbl.Parent = KeyRow

local KeyBtn = Instance.new("TextButton")
KeyBtn.Size = UDim2.fromOffset(104, 26)
KeyBtn.Position = UDim2.new(1, -116, 0.5, -13)
KeyBtn.BackgroundColor3 = Theme.Well
KeyBtn.BackgroundTransparency = 0.2
KeyBtn.Text = State.ToggleKey.Name
KeyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyBtn.Font = fMono
KeyBtn.TextSize = 11
KeyBtn.AutoButtonColor = false
KeyBtn.ZIndex = 5
KeyBtn.Parent = KeyRow
corner(KeyBtn, 6, 0)

local bindingKey = false
KeyBtn.MouseButton1Click:Connect(function()
	bindingKey = true
	KeyBtn.Text = "..."
	KeyBtn.TextColor3 = Theme.Muted
end)

local ActionRow = Instance.new("Frame")
ActionRow.Name = "ActionRow"
ActionRow.Size = UDim2.new(1, 0, 0, 38)
ActionRow.BackgroundTransparency = 1
ActionRow.LayoutOrder = 8
ActionRow.ZIndex = 4
ActionRow.Parent = PageSettings

local ResetBtn = Instance.new("TextButton")
ResetBtn.Size = UDim2.new(0.5, -4, 1, 0)
ResetBtn.BackgroundColor3 = Theme.Row
ResetBtn.Text = "Reset Position"
ResetBtn.TextColor3 = Theme.Text
ResetBtn.Font = fSemi
ResetBtn.TextSize = 13
ResetBtn.AutoButtonColor = false
ResetBtn.ZIndex = 5
ResetBtn.Parent = ActionRow
corner(ResetBtn, 8, 0)
stroke(ResetBtn, Color3.fromRGB(255, 255, 255), 1, 0.75)

local UnloadBtn = Instance.new("TextButton")
UnloadBtn.Size = UDim2.new(0.5, -4, 1, 0)
UnloadBtn.Position = UDim2.new(0.5, 4, 0, 0)
UnloadBtn.BackgroundColor3 = Theme.DangerBg
UnloadBtn.BackgroundTransparency = 0.15
UnloadBtn.Text = "Unload"
UnloadBtn.TextColor3 = Theme.Danger
UnloadBtn.Font = fSemi
UnloadBtn.TextSize = 13
UnloadBtn.AutoButtonColor = false
UnloadBtn.ZIndex = 5
UnloadBtn.Parent = ActionRow
corner(UnloadBtn, 8, 0)
stroke(UnloadBtn, Theme.Danger, 1, 0.55)

local DEFAULT_WIN_POS = UDim2.new(0.5, -math.floor(PANEL_WIDTH / 2), 0.5, -math.floor(PANEL_HEIGHT / 2))
local DEFAULT_ORB_POS = UDim2.new(0, 20, 0.5, -27)

ResetBtn.MouseButton1Click:Connect(function()
	tw(MainFrame, 0.2, { Position = DEFAULT_WIN_POS })
	if FloatingToggle then
		tw(FloatingToggle, 0.2, { Position = DEFAULT_ORB_POS })
	end
	tw(HudBox, 0.2, { Position = HUD_POS })
end)

SearchBox.Focused:Connect(function()
	TweenService:Create(SearchStroke, TweenInfo.new(0.15), { Transparency = 0.25 }):Play()
end)

SearchBox.FocusLost:Connect(function()
	TweenService:Create(SearchStroke, TweenInfo.new(0.15), { Transparency = 0.72 }):Play()
end)

SearchBox:GetPropertyChangedSignal("Text"):Connect(filterContentElements)

ContentArea.ChildAdded:Connect(function(child)
	if child:IsA("GuiObject") then
		task.defer(filterContentElements)
	end
end)

local function makeDraggable(targetFrame, onTap)
	local dragging = false
	local activeInput = nil
	local dragStart = nil
	local startPos = nil
	local movedDistance = 0
	local TAP_THRESHOLD = 6

	targetFrame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
			if not dragging then
				dragging = true
				activeInput = input
				dragStart = input.Position
				startPos = targetFrame.Position
				movedDistance = 0
			end
		end
	end)

	targetFrame.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement) then
			activeInput = input
		end
	end)

	track(UserInputService.InputChanged:Connect(function(input)
		if dragging and input == activeInput and dragStart and startPos then
			local delta = input.Position - dragStart
			movedDistance = math.max(movedDistance, delta.Magnitude)
			targetFrame.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end))

	track(UserInputService.InputEnded:Connect(function(input)
		if dragging and input == activeInput then
			local wasTap = movedDistance <= TAP_THRESHOLD
			dragging = false
			activeInput = nil
			if wasTap and typeof(onTap) == "function" then
				onTap()
			end
		end
	end))
end

FloatingToggle = Instance.new("ImageButton")
FloatingToggle.Name = "FloatingToggle"
FloatingToggle.Size = UDim2.fromOffset(54, 54)
FloatingToggle.Position = DEFAULT_ORB_POS
FloatingToggle.BackgroundColor3 = Color3.fromRGB(14, 14, 17)
FloatingToggle.BorderSizePixel = 0
FloatingToggle.Image = ResolvedBrandLogo
FloatingToggle.ScaleType = Enum.ScaleType.Crop
FloatingToggle.AutoButtonColor = false
FloatingToggle.Active = true
FloatingToggle.ZIndex = 20
FloatingToggle.Parent = ScreenGui
corner(FloatingToggle, 14, 0)

local ToggleStroke = stroke(FloatingToggle, Color3.fromRGB(255, 255, 255), 1.5, 0.2)

local function setHubVisible(state)
	MainFrame.Visible = state
	local targetTransp = state and 0.2 or 0.75
	TweenService:Create(ToggleStroke, TweenInfo.new(0.18), { Transparency = targetTransp }):Play()
end

CloseButton.MouseButton1Click:Connect(function()
	setHubVisible(false)
end)

makeDraggable(MainFrame, nil)
makeDraggable(FloatingToggle, function()
	setHubVisible(not MainFrame.Visible)
end)

track(UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if bindingKey then
		if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode ~= Enum.KeyCode.Unknown then
			bindingKey = false
			State.ToggleKey = input.KeyCode
			KeyBtn.Text = input.KeyCode.Name
			KeyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
			updateStatus()
			saveCfg()
		end
		return
	end
	if not gameProcessed and input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == State.ToggleKey then
		setHubVisible(not MainFrame.Visible)
	end
end))

do
	local dragInp, dStart, pStart = nil, Vector3.zero, HudBox.Position
	HudBox.InputBegan:Connect(function(inp)
		if not dragInp and (inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch) then
			dragInp = inp
			dStart = inp.Position
			pStart = HudBox.Position
		end
	end)
	track(UserInputService.InputChanged:Connect(function(inp)
		if not dragInp then return end
		if (dragInp.UserInputType == Enum.UserInputType.Touch and inp == dragInp)
			or (dragInp.UserInputType == Enum.UserInputType.MouseButton1 and inp.UserInputType == Enum.UserInputType.MouseMovement) then
			local d = inp.Position - dStart
			local cam = workspace.CurrentCamera
			local vp = cam and cam.ViewportSize or Vector2.new(1920, 1080)
			local w = math.max(120, HudBox.AbsoluteSize.X)
			local h = math.max(64, HudBox.AbsoluteSize.Y)
			local nx = math.clamp(pStart.X.Offset + d.X, 6, math.max(6, vp.X - w - 6))
			local ny = math.clamp(pStart.Y.Offset + d.Y, 6, math.max(6, vp.Y - h - 6))
			HudBox.Position = UDim2.fromOffset(nx, ny)
		end
	end))
	track(UserInputService.InputEnded:Connect(function(inp)
		if dragInp and inp == dragInp then
			dragInp = nil
		end
	end))
end

local vpConn = nil
local function onViewportChanged()
	if not alive then return end
	local sc = getScale()
	WinScale.Scale = sc
	HudScale.Scale = math.clamp(sc, 0.62, 1.0)
	local cam = workspace.CurrentCamera
	local vp = cam and cam.ViewportSize
	if vp and vp.X > 0 and vp.Y > 0 then
		local w = math.max(120, HudBox.AbsoluteSize.X)
		local h = math.max(64, HudBox.AbsoluteSize.Y)
		HudBox.Position = UDim2.fromOffset(
			math.clamp(HudBox.Position.X.Offset, 6, math.max(6, vp.X - w - 6)),
			math.clamp(HudBox.Position.Y.Offset, 6, math.max(6, vp.Y - h - 6))
		)
	end
end

local function watchCamera()
	if vpConn then pcall(function() vpConn:Disconnect() end) end
	local cam = workspace.CurrentCamera
	if cam then
		vpConn = track(cam:GetPropertyChangedSignal("ViewportSize"):Connect(onViewportChanged))
	end
end
watchCamera()
track(workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(watchCamera))

local lastHudTick, lastCdMax = 0, 0
track(RunService.RenderStepped:Connect(function()
	if not alive then return end

	local now = os.clock()
	if HudBox.Visible and (now - lastHudTick) >= 0.06 then
		lastHudTick = now

		local readyAt = lp:GetAttribute("ThrowReadyAt")
		local cdRem = (type(readyAt) == "number") and math.max(0, readyAt - workspace:GetServerTimeNow()) or 0
		if cdRem > lastCdMax then
			lastCdMax = cdRem
		elseif cdRem <= 0.02 then
			lastCdMax = 0
		end

		if cdRem > 0.05 then
			HudCdLbl.Text = string.format("CD: %.1fs", cdRem)
			HudCdLbl.TextColor3 = Theme.Amber
		else
			HudCdLbl.Text = "CD: Ready"
			HudCdLbl.TextColor3 = Theme.Text
		end

		local st = DataCtrl and DataCtrl:Get("Stats")
		local totalCaught = (type(st) == "table" and tonumber(st.TotalCaught)) or (DataCtrl and tonumber(DataCtrl:Get("Throws"))) or 0
		HudTotalLbl.Text = "Total Catches: " .. tostring(math.floor(totalCaught))

		if State.AutoCycle then
			local isTrain = (phase == "Train")

			HudModeLbl.Text = "Auto Cycle"
			HudPhasePill.Text = isTrain and "TRAIN" or "THROW"
			HudPhasePill.TextColor3 = Theme.Text
			HudPhaseStroke.Transparency = isTrain and 0.35 or 0.7

			if isTrain then
				local dur = math.max(1, phaseDur)
				local elapsed = math.clamp(now - phaseStart, 0, dur)
				local left = math.max(0, dur - elapsed)
				HudTimerLbl.Text = "Next: Throw"
				HudTimerVal.Text = string.format("%.1fs / %ds", left, dur)
				HudFill.Size = UDim2.fromScale(math.clamp(1 - (elapsed / dur), 0, 1), 1)
			else
				local target = math.max(1, State.ThrowCatches)
				local done = math.min(phaseCatches, target)
				HudTimerLbl.Text = "Catches"
				HudTimerVal.Text = string.format("%d / %d", done, target)
				HudFill.Size = UDim2.fromScale(math.clamp(done / target, 0, 1), 1)
			end

			HudStatLbl.Text = "Cycles: " .. tostring(cycleCount)
			HudStatLbl.TextColor3 = Theme.Muted
		elseif State.AutoThrow then
			HudModeLbl.Text = "Auto Throw"
			HudPhasePill.Text = State.InstantThrow and "INSTANT" or "THROW"
			HudPhasePill.TextColor3 = Theme.Text
			HudPhaseStroke.Transparency = 0.45

			HudTimerLbl.Text = "Throw CD"
			if cdRem > 0.05 then
				HudTimerVal.Text = string.format("%.1fs", cdRem)
				local a = (lastCdMax > 0) and math.clamp(1 - (cdRem / lastCdMax), 0, 1) or 0
				HudFill.Size = UDim2.fromScale(a, 1)
			else
				HudTimerVal.Text = "Ready"
				HudFill.Size = UDim2.fromScale(1, 1)
			end

			HudStatLbl.Text = "Catches: " .. tostring(throwCount)
			HudStatLbl.TextColor3 = Theme.Muted
		elseif State.AutoTrain then
			local isRun = lp:GetAttribute("Training") == true or (TrainCtrl and type(TrainCtrl.IsRunning) == "function" and TrainCtrl.IsRunning())
			HudModeLbl.Text = "Auto Train"
			HudPhasePill.Text = isRun and "ACTIVE" or "WAIT"
			HudPhasePill.TextColor3 = Theme.Text
			HudPhaseStroke.Transparency = isRun and 0.35 or 0.7

			HudTimerLbl.Text = "Status"
			HudTimerVal.Text = isRun and "Training" or "Starting"
			HudFill.Size = UDim2.fromScale(isRun and 1 or 0.35, 1)

			HudStatLbl.Text = State.AntiAfk and "AFK: Safe" or "AFK: Off"
			HudStatLbl.TextColor3 = State.AntiAfk and Theme.Text or Theme.Dim
		end
	end
end))

local function cleanup()
	alive = false
	pcall(setAntiAfk, false)
	if ThrowMeter then ThrowMeter.TestAutoTap = nil end
	if remoteThrowing and Remotes then
		remoteThrowing = false
		task.spawn(pcall, Remotes.Invoke, "Throw_Cancel", "Unload")
	end
	if remoteTraining and Remotes then
		remoteTraining = false
		task.spawn(pcall, Remotes.Invoke, "Training_Stop")
	end
	for _, c in pairs(conns) do
		pcall(function() c:Disconnect() end)
	end
	table.clear(conns)
	pcall(function() if ScreenGui then ScreenGui:Destroy() end end)
end

local function hit2x()
	local tseq = pg:FindFirstChild("TrainingSequence")
	local layer = tseq and tseq:FindFirstChild("TapBonusLayer", true)
	local btn = layer and layer:FindFirstChildWhichIsA("ImageButton")
	if btn and btn.Parent and btn.Active and type(firesignal) == "function" then
		pcall(firesignal, btn.Activated)
		return true
	end
	return false
end

if Remotes then
	local ok, ev = pcall(Remotes.Event, "Training_Bonus")
	if ok and ev then
		track(ev.OnClientEvent:Connect(function(bonusId)
			if not alive or bonusId == nil then return end
			if State.AutoTrain or State.AutoCycle then
				task.delay(0.18, function()
					if not alive or not (State.AutoTrain or State.AutoCycle) then return end
					if not hit2x() then
						pcall(Remotes.Invoke, "Training_TapBonus", bonusId)
					end
				end)
			end
		end))
	end
end

track(pg.DescendantAdded:Connect(function(d)
	if not alive or not (State.AutoTrain or State.AutoCycle) then return end
	if d:IsA("ImageButton") and d.Parent and d.Parent.Name == "TapBonusLayer" then
		task.delay(0.18, function()
			if alive and (State.AutoTrain or State.AutoCycle) and d.Parent and d.Active and type(firesignal) == "function" then
				pcall(firesignal, d.Activated)
			end
		end)
	end
end))

track(lp.Idled:Connect(onIdled))
setAntiAfk(State.AntiAfk)

task.spawn(function()
	while alive do
		if shouldThrow() then
			doThrow(shouldThrow)
		else
			task.wait(0.15)
		end
	end
end)

task.spawn(function()
	while alive do
		if shouldTrain() then
			local stand = DataCtrl and (DataCtrl:Get("Stand") or 0) or 0
			local running = TrainCtrl and type(TrainCtrl.IsRunning) == "function" and TrainCtrl.IsRunning()
			if stand < 1 then
				task.wait(0.8)
			elseif ClientState and ClientState.Busy == "Throw" then
				task.wait(0.25)
			elseif not running and lp:GetAttribute("Training") ~= true then
				local char = lp.Character
				local hrp = char and char:FindFirstChild("HumanoidRootPart")
				local spot = getTrainCF()
				if hrp and spot and (hrp.Position - spot.Position).Magnitude > 10 then
					hrp.AssemblyLinearVelocity = Vector3.zero
					hrp.CFrame = spot
					task.wait(0.15)
				end
				if TrainCtrl and type(TrainCtrl.Start) == "function" then
					remoteTraining = true
					task.spawn(TrainCtrl.Start)
					task.wait(0.6)
				elseif Remotes then
					local okS, res = pcall(Remotes.Invoke, "Training_Start")
					if okS and type(res) == "table" and res.Ok then
						remoteTraining = true
					else
						task.wait(0.8)
					end
				else
					task.wait(0.5)
				end
			else
				hit2x()
				task.wait(0.3)
			end
		else
			if remoteTraining or (TrainCtrl and type(TrainCtrl.IsRunning) == "function" and TrainCtrl.IsRunning()) then
				stopTrain()
			end
			task.wait(0.2)
		end
	end
end)

task.spawn(function()
	while alive do
		if State.AutoCycle then
			local stand = DataCtrl and (DataCtrl:Get("Stand") or 0) or 0
			if stand >= 1 then
				phase = "Train"
				phaseStart = os.clock()
				phaseDur = State.TrainTime
				if not waitWhile(State.TrainTime, function() return State.AutoCycle end) then
					stopTrain()
					continue
				end
				stopTrain()
				task.wait(0.25)
			end

			phase = "Throw"
			phaseCatches = 0
			while alive and State.AutoCycle and phaseCatches < State.ThrowCatches do
				task.wait(0.1)
			end
			if not State.AutoCycle then
				continue
			end
			cycleCount += 1
			task.wait(0.25)
		else
			task.wait(0.25)
		end
	end
end)

task.spawn(function()
	local freeCd, idxCd = 0, 0
	while alive do
		if State.AutoClaim and Remotes and DataCtrl then
			local off = DataCtrl:Get("OfflinePending")
			if type(off) == "table" and ((tonumber(off.Base) or 0) > 0 or (tonumber(off.DoubleBase) or 0) > 0) then
				pcall(Remotes.Invoke, "Offline_Claim")
			end
			if DataCtrl:Get("FreeAnimalClaimed") == false and os.clock() >= freeCd then
				local ok, res = pcall(Remotes.Invoke, "Shop_ClaimFree")
				if not (ok and type(res) == "table" and res.Ok) then
					freeCd = os.clock() + 30
				end
			end
			if IndexRewardsConfig and IndexCtrl and os.clock() >= idxCd then
				for _, col in pairs(IndexRewardsConfig.Collections or {}) do
					if not alive or not State.AutoClaim then break end
					local ok, st = pcall(IndexCtrl.State, col.Key)
					if ok and st == "Claim" then
						pcall(Remotes.Invoke, "IndexRewards_Claim", col.Key)
						task.wait(0.2)
					end
				end
				idxCd = os.clock() + 12
			end
		end
		task.wait(6)
	end
end)

local function rarityOf(name)
	if not (AnimalEconomy and RarityConfig and RarityConfig.ByName) then return 1 end
	local econ = (type(AnimalEconomy.Get) == "function" and AnimalEconomy.Get(name))
		or (AnimalEconomy.List and AnimalEconomy.List[name])
	local info = RarityConfig.ByName[econ and econ.Rarity or "Common"]
	return (info and tonumber(info.Index)) or 1
end

local function ownsFood(tbl, idx)
	return type(tbl) == "table" and (tbl[idx] == true or tbl[tostring(idx)] == true)
end

task.spawn(function()
	while alive do
		local active = State.AutoEquipBest or State.AutoSell or State.AutoBuyFood or State.AutoUpStand or State.AutoUpFence
		if active and Remotes and DataCtrl then
			if State.AutoEquipBest then
				local animals = DataCtrl:Get("Animals")
				if type(animals) == "table" then
					for _, v in pairs(animals) do
						if type(v) == "table" and v.Placed ~= true then
							pcall(Remotes.Invoke, "Plot_EquipBest")
							task.wait(0.45)
							break
						end
					end
				end
			end

			if State.AutoSell then
				local animals = DataCtrl:Get("Animals")
				if type(animals) == "table" then
					if State.KeepRarity == "Sell All" and not State.KeepMutated then
						for _, v in pairs(animals) do
							if type(v) == "table" and v.Placed ~= true then
								pcall(Remotes.Invoke, "Plot_SellAll")
								task.wait(0.2)
								break
							end
						end
					else
						local minKeep = 999
						if State.KeepRarity ~= "Sell All" then
							local info = RarityConfig and RarityConfig.ByName and RarityConfig.ByName[State.KeepRarity]
							minKeep = (info and tonumber(info.Index)) or 3
						end
						local sellIds = {}
						for id, v in pairs(animals) do
							if type(v) == "table" and v.Placed ~= true then
								local mut = type(v.Mutation) == "string" and v.Mutation ~= ""
								if not (State.KeepMutated and mut) and rarityOf(tostring(v.ModelName or "")) < minKeep then
									table.insert(sellIds, tostring(id))
								end
							end
						end
						for _, id in pairs(sellIds) do
							if not alive or not State.AutoSell then break end
							pcall(Remotes.Invoke, "Plot_SellAnimal", id)
							task.wait(0.15)
						end
					end
				end
			end

			if State.AutoBuyFood and FoodsConfig and BalanceCurve then
				local money = tonumber(DataCtrl:Get("Money")) or 0
				local owned = DataCtrl:Get("OwnedFoods")
				local eq = tonumber(DataCtrl:Get("EquippedFood")) or 1
				local best, buyIdx = eq, nil

				for i = 1, FoodsConfig.CountAll() do
					local f = FoodsConfig.GetAny(i)
					if f and not FoodsConfig.IsLocked(i) then
						local idx = tonumber(f.Index) or i
						if ownsFood(owned, idx) then
							if idx > best then best = idx end
						elseif idx > best then
							local price = tonumber(BalanceCurve.GetItemPrice(lp, f)) or math.huge
							if money >= price then buyIdx = idx end
						end
					end
				end

				if buyIdx then
					local ok, res = pcall(Remotes.Invoke, "Shop_Buy", buyIdx)
					if ok and type(res) == "table" and res.Ok and buyIdx > best then
						best = buyIdx
					end
					task.wait(0.15)
				end
				if best > (tonumber(DataCtrl:Get("EquippedFood")) or 1) then
					pcall(Remotes.Invoke, "Shop_Equip", best)
					task.wait(0.1)
				end
			end

			if State.AutoUpStand and StandsConfig and BalanceCurve then
				local cur = tonumber(DataCtrl:Get("Stand")) or 0
				local nxt = StandsConfig.Get(cur + 1)
				if nxt then
					local money = tonumber(DataCtrl:Get("Money")) or 0
					local price = tonumber(BalanceCurve.GetItemPrice(lp, nxt)) or math.huge
					if money >= price then
						pcall(Remotes.Invoke, "Stand_Upgrade")
						task.wait(0.2)
					end
				end
			end

			if State.AutoUpFence and FenceConfig then
				local cur = tonumber(DataCtrl:Get("FenceLevel")) or 0
				local nxt = FenceConfig.Get(cur + 1)
				if nxt then
					local money = tonumber(DataCtrl:Get("Money")) or 0
					if money >= (tonumber(nxt.Price) or math.huge) then
						pcall(Remotes.Invoke, "Plot_UpgradeFence")
						task.wait(0.2)
					end
				end
			end

			task.wait(2.5)
		else
			task.wait(0.5)
		end
	end
end)

env.KerrHubCleanup = cleanup
UnloadBtn.MouseButton1Click:Connect(function()
	cleanup()
	env.KerrHubCleanup = nil
end)

syncPerfect()
updateAlpha()
updateGlow()
updateStatus()
selectTab("Throw")
