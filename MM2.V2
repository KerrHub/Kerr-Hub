--[[
	WARNING: Heads up! This script has not been verified by ScriptBlox. Use at your own risk!
]]
-- KERR HUB V 2.0 · MM2
-- By biyxznd
-- Discord: https://discord.gg/QxRKp9wNeE

-- RIGHT SHIFT = Open / Close Menu | END = Emergency Stop

if getgenv and getgenv().KerrHubUnload then
	pcall(getgenv().KerrHubUnload)
end

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local CoreGui = game:GetService("CoreGui")
local Lighting = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local MarketplaceService = game:GetService("MarketplaceService")
local SoundService = game:GetService("SoundService")
local CollectionService = game:GetService("CollectionService")
local TextChatService = game:GetService("TextChatService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera
local DISCORD_INVITE = "https://discord.gg/QxRKp9wNeE"
local DEFAULT_BG_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/oha.jpeg"
local DEFAULT_LOGO_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/ee9e294b-1188-4e15-a17d-e98e53669cdb.jpeg"
local DEFAULT_TOGGLE_LOGO_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/ee9e294b-1188-4e15-a17d-e98e53669cdb.jpeg"

local Config = {
	RoleReveals = true,
	GunDropAlert = true,

	Aimbot = false,
	AutoShoot = false,
	SilentAim = true,
	AimPrediction = true,
	PingComp = false,
	ProjectileSpeed = 185,
	AimTargetPart = "Head",
	FOVRadius = 180,
	ShowFOV = false,
	GrabGunAuto = false,
	GunGrabDist = 300,

	KillAll1s = false,
	KillAura = false,
	KillMode = "Legit",
	KnifeSilentAim = true,
	AutoSilentKnife = false,
	AuraRange = 18,
	ShowAuraRing = false,
	ProximityKnife = true,
	KnifeProxDist = 20,

	FollowMurderer = false,
	FollowDist = 18,

	AutoFarmEnabled = false,
	AutoFarmEgg = false,
	AutoFarmBeachBall = false,
	AutoFarmMode = "Teleport",
	AutoFarmTeleportDelay = 0,
	AutoFarmMoveSpeed = 50,
	AutoFarmWalkSpeed = 32,
	AutoFarmInterval = 0.5,
	BagFullStop = true,
	BagFullAction = "Pause",
	SafeUndergroundFarm = false,
	AutoEscapeMurderer = false,
	EscapeMurdererDist = 25,

	HighlightIESP = false,
	NameESP = true,
	BoxESP = true,
	HealthBarESP = true,
	TracerESP = false,
	GunDropESP = true,
	ESPAlerts = true,
	ESPDistanceMax = 650,
	CoinESP = true,
	FreeXRay = false,
	RoundHUD = true,

	FlingPower = 185,
	LoopFlingTarget = false,

	EmoteAutoStop = true,

	FakeDead = false,
	Spinbot = false,
	SpinSpeed = 28,
	SpeedEnabled = false,
	SpeedValue = 24,
	JumpEnabled = false,
	JumpValue = 50,
	InfiniteJump = false,
	FlyEnabled = false,
	FlySpeed = 48,
	WallHop = false,
	WallHopBoost = 52,
	Noclip = false,

	AntiFling = true,
	Fullbright = false,
	NoFog = false,
	DisableParticles = false,
	AntiAFK = true
}

local DefaultConfig = {}
for k, v in pairs(Config) do
	DefaultConfig[k] = v
end

local CONFIG_FOLDER = "KerrHub"
local CONFIG_FILE = CONFIG_FOLDER .. "/mm2_config_v2.json"

local function LoadSavedConfig()
	if isfile and isfile(CONFIG_FILE) then
		local ok, data = pcall(function()
			return HttpService:JSONDecode(readfile(CONFIG_FILE))
		end)
		if ok and type(data) == "table" then
			for k, v in pairs(data) do
				if Config[k] ~= nil then
					if typeof(v) == "EnumItem" then
						Config[k] = v.Name
					else
						Config[k] = v
					end
				end
			end
			if Config.HighlightIESP == nil then
				if data.HighlightI ~= nil then
					Config.HighlightIESP = data.HighlightI and true or false
				elseif data.PlayerESP ~= nil then
					Config.HighlightIESP = data.PlayerESP and true or false
				elseif data.HighlightMurderer ~= nil or data.HighlightSheriff ~= nil or data.HighlightInnocent ~= nil then
					Config.HighlightIESP = (data.HighlightMurderer or data.HighlightSheriff or data.HighlightInnocent) and true or false
				end
			end
			return true
		end
	end
	return false
end

local saveDebounce = false
local function AutoSaveConfig()
	if not writefile then return end
	if saveDebounce then return end
	saveDebounce = true
	task.delay(0.25, function()
		saveDebounce = false
		pcall(function()
			if makefolder and not isfolder(CONFIG_FOLDER) then
				makefolder(CONFIG_FOLDER)
			end
			local payload = {}
			for k, v in pairs(Config) do
				if typeof(v) == "EnumItem" then
					payload[k] = v.Name
				else
					payload[k] = v
				end
			end
			writefile(CONFIG_FILE, HttpService:JSONEncode(payload))
		end)
	end)
end

LoadSavedConfig()

local Defaults = {
	bg = Color3.fromRGB(18, 14, 20),
	side = Color3.fromRGB(22, 17, 25),
	row = Color3.fromRGB(29, 23, 33),
	rowHover = Color3.fromRGB(39, 30, 44),
	text = Color3.fromRGB(236, 237, 245),
	sub = Color3.fromRGB(151, 136, 158),
	ACCENT = Color3.fromRGB(211, 164, 232),
	off = Color3.fromRGB(58, 48, 64),
	good = Color3.fromRGB(100, 240, 180),
	bad = Color3.fromRGB(240, 80, 100),
	stroke = Color3.fromRGB(49, 39, 55),
	chip = Color3.fromRGB(25, 19, 28)
}

local C = {}
for k, v in pairs(Defaults) do C[k] = v end

local Colors = {
	Background = C.bg,
	SidebarBg = C.side,
	CardBg = C.side,
	ControlBg = C.chip,
	BorderPurple = C.stroke,
	PurplePrimary = C.ACCENT,
	PurpleAccent = C.ACCENT,
	PurpleDark = C.off,
	PurpleGlow = C.ACCENT,
	PurpleMuted = C.sub,
	TextPrimary = C.text,
	TextMuted = C.sub,
	TextSubtle = C.sub,
	Divider = C.stroke,
	AccentGreen = C.good,
	AccentRed = C.bad,
	AccentBlue = Color3.fromRGB(96, 165, 250),
	AccentYellow = Color3.fromRGB(251, 191, 36)
}

local FEATURE_ROW_TRANSPARENCY = 0.28
local FEATURE_CONTROL_TRANSPARENCY = 0.22

local espFolder = CoreGui:FindFirstChild("KerrHub_MM2_ESP") or (LocalPlayer:FindFirstChild("PlayerGui") and LocalPlayer.PlayerGui:FindFirstChild("KerrHub_MM2_ESP"))
if not espFolder then
	espFolder = Instance.new("Folder")
	espFolder.Name = "KerrHub_MM2_ESP"
	pcall(function() espFolder.Parent = CoreGui end)
	if not espFolder.Parent and LocalPlayer:FindFirstChild("PlayerGui") then
		espFolder.Parent = LocalPlayer.PlayerGui
	end
end

local activeConnections = {}
local trackedCoinESP = {}
local savedXRayTransparencies = {}
local isFlinging = false
local flingStartedAt = 0
local isKillAllRunning = false
local isTeleportingServer = false
local selectedFlingPlayerName = nil
local lastWallHopTick = 0
local lastGunDropAlerted = nil
local lastEscapeTick = 0
local scriptActive = true

-- ESP STATE VARIABLES
local Murder, Sheriff, Hero = nil, nil, nil
local roles = {}
local KnownMurderer = nil
local ESPDrawings = {}

-- EMOTES ENGINE STATE
local EMOTES = {
	{ name = "Take the L", id = "74430100028293" },
	{ name = "Gamgam Style", id = "129764254213842" },
	{ name = "Fly", id = "77529400769588" },
	{ name = "Zombie Walk", id = "81931167118728" },
	{ name = "Jamal Brasil", id = "83796130837213" },
	{ name = "Headless Korblox", id = "84323682148776" },
	{ name = "Insane Bug", id = "86036950557685" },
	{ name = "Kick", id = "92249489340640" },
	{ name = "Mini Box", id = "113994067684875" },
}

local emoteAutoStop = Config.EmoteAutoStop
local emoteMoveConn = nil
local emoteStateConn = nil
local currentEmoteTrack = nil

local function stopCurrentEmote()
	if emoteMoveConn then
		pcall(function() emoteMoveConn:Disconnect() end)
		emoteMoveConn = nil
	end
	if emoteStateConn then
		pcall(function() emoteStateConn:Disconnect() end)
		emoteStateConn = nil
	end
	if currentEmoteTrack then
		pcall(function() currentEmoteTrack:Stop(0.1) end)
		pcall(function() currentEmoteTrack:Destroy() end)
		currentEmoteTrack = nil
	end
end

local function bindEmoteAutoStop(hum)
	if emoteMoveConn then
		pcall(function() emoteMoveConn:Disconnect() end)
		emoteMoveConn = nil
	end
	if emoteStateConn then
		pcall(function() emoteStateConn:Disconnect() end)
		emoteStateConn = nil
	end
	if not hum or not emoteAutoStop then return end

	emoteMoveConn = hum:GetPropertyChangedSignal("MoveDirection"):Connect(function()
		if emoteAutoStop and currentEmoteTrack and hum.MoveDirection.Magnitude > 0.05 then
			stopCurrentEmote()
		end
	end)

	emoteStateConn = hum.StateChanged:Connect(function(_, newState)
		if emoteAutoStop and currentEmoteTrack and (
			newState == Enum.HumanoidStateType.Jumping
			or newState == Enum.HumanoidStateType.Freefall
		) then
			stopCurrentEmote()
		end
	end)
end

-- MOBILE + PC FLY ENGINE
local flyBodyPos = nil
local flyBodyGyro = nil

local function stopFlyPhysics()
	if flyBodyPos then
		pcall(function() flyBodyPos:Destroy() end)
		flyBodyPos = nil
	end
	if flyBodyGyro then
		pcall(function() flyBodyGyro:Destroy() end)
		flyBodyGyro = nil
	end
	local char = LocalPlayer and LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum and hum.Parent and hum.Health > 0 and hum.PlatformStand then
		pcall(function()
			hum.PlatformStand = false
			hum:ChangeState(Enum.HumanoidStateType.GettingUp)
		end)
	end
end

local function updateFlyPhysics(char, root, hum, dt)
	if not Config.FlyEnabled or isFlinging or not char or not root or not hum or hum.Health <= 0 then
		stopFlyPhysics()
		return
	end

	if not flyBodyPos or flyBodyPos.Parent ~= root then
		if flyBodyPos then pcall(function() flyBodyPos:Destroy() end) end
		local bp = Instance.new("BodyPosition")
		bp.Name = "KerrHubFlyPos"
		bp.MaxForce = Vector3.new(1e7, 1e7, 1e7)
		bp.P = 1e5
		bp.D = 250
		bp.Position = root.Position
		bp.Parent = root
		flyBodyPos = bp
	end

	if not flyBodyGyro or flyBodyGyro.Parent ~= root then
		if flyBodyGyro then pcall(function() flyBodyGyro:Destroy() end) end
		local bg = Instance.new("BodyGyro")
		bg.Name = "KerrHubFlyGyro"
		bg.MaxTorque = Vector3.new(1e7, 1e7, 1e7)
		bg.P = 1e5
		bg.D = 200
		bg.CFrame = root.CFrame
		bg.Parent = root
		flyBodyGyro = bg
	end

	local flySpd = math.clamp(tonumber(Config.FlySpeed) or 48, 16, 140)
	local moveDir = hum.MoveDirection
	local camCF = Camera and Camera.CFrame or root.CFrame

	local wishDir = Vector3.zero
	if moveDir.Magnitude > 0.05 then
		local forward = camCF.LookVector
		local right = camCF.RightVector
		local flatForward = Vector3.new(forward.X, 0, forward.Z)
		if flatForward.Magnitude > 0.01 then flatForward = flatForward.Unit end
		local flatRight = Vector3.new(right.X, 0, right.Z)
		if flatRight.Magnitude > 0.01 then flatRight = flatRight.Unit end

		local relMove = camCF:VectorToObjectSpace(moveDir)
		wishDir = (flatForward * (-relMove.Z)) + (flatRight * relMove.X)
		if wishDir.Magnitude > 0.05 then
			wishDir = wishDir.Unit
		end
	end

	local vertDir = 0
	if not UserInputService.KeyboardEnabled then
		if moveDir.Magnitude > 0.05 then
			vertDir = camCF.LookVector.Y * (-camCF:VectorToObjectSpace(moveDir).Z)
		end
		if hum.Jump then
			vertDir = vertDir + 0.75
		end
	else
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			vertDir = vertDir + 0.75
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.C) then
			vertDir = vertDir - 0.75
		end
	end

	local stepDt = math.clamp(dt or 0.016, 0.001, 0.05)
	local moveVec = (wishDir * flySpd) + Vector3.new(0, vertDir * flySpd, 0)
	local nextPos = root.Position + (moveVec * stepDt)

	local flatLook = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
	if flatLook.Magnitude < 0.01 then
		flatLook = Vector3.new(0, 0, -1)
	else
		flatLook = flatLook.Unit
	end

	pcall(function()
		hum.PlatformStand = true
		root.AssemblyLinearVelocity = Vector3.zero
		root.AssemblyAngularVelocity = Vector3.zero
		flyBodyPos.Position = nextPos
		local lookCF = CFrame.lookAt(nextPos, nextPos + flatLook)
		flyBodyGyro.CFrame = lookCF
		root.CFrame = lookCF
	end)
end

local function safeDrawingNew(className)
	if not Drawing or not Drawing.new then return nil end
	local ok, obj = pcall(Drawing.new, className)
	return ok and obj or nil
end

local function safeRemoveDrawing(obj)
	if obj then
		pcall(function() obj:Remove() end)
	end
end

local function fireTouch(part1, part2)
	if firetouchinterest and part1 and part2 then
		local ft = firetouchinterest
		pcall(ft, part1, part2, true)
		pcall(ft, part1, part2, 0)
		pcall(ft, part1, part2, false)
		pcall(ft, part1, part2, 1)
	end
end

local function clearCoinESP()
	for k, bb in pairs(trackedCoinESP) do
		if bb then
			pcall(function() bb:Destroy() end)
		end
		trackedCoinESP[k] = nil
	end
end

local function setFreeXRayEnabled(enabled)
	if enabled then
		for _, obj in ipairs(Workspace:GetDescendants()) do
			if obj:IsA("BasePart") and not Players:GetPlayerFromCharacter(obj.Parent) and not Players:GetPlayerFromCharacter(obj.Parent and obj.Parent.Parent) then
				if obj.Name ~= "KerrHub_AuraRing" and savedXRayTransparencies[obj] == nil then
					if obj.Transparency < 0.75 then
						savedXRayTransparencies[obj] = obj.Transparency
						pcall(function() obj.LocalTransparencyModifier = 0.72 end)
					end
				end
			end
		end
	else
		for part, _ in pairs(savedXRayTransparencies) do
			if part and part.Parent then
				pcall(function() part.LocalTransparencyModifier = 0 end)
			end
		end
		savedXRayTransparencies = {}
	end
end

local function getRootPart(char)
	if not char then return nil end
	return char:FindFirstChild("HumanoidRootPart")
		or char:FindFirstChild("Torso")
		or char:FindFirstChild("UpperTorso")
		or char:FindFirstChildWhichIsA("BasePart")
end

local function getHumanoid(char)
	if not char then return nil end
	return char:FindFirstChildOfClass("Humanoid")
end

local function isPlayerAlive(p)
	if not p or not p.Character then return false end
	local hum = getHumanoid(p.Character)
	if not hum or hum.Health <= 0 then
		return false
	end
	local data = roles[p.Name]
	if data then
		return not data.Killed and not data.Dead
	end
	return true
end

local function getActiveMap()
	for _, c in ipairs(Workspace:GetChildren()) do
		if c:IsA("Model") and not string.find(string.lower(c.Name), "lobby") and not Players:GetPlayerFromCharacter(c) then
			if c:FindFirstChild("Spawns") or c:FindFirstChild("CoinAreas") or c:FindFirstChild("CoinContainer") or c:FindFirstChild("Base") then
				return c
			end
		end
	end
	return nil
end

local function getLobbyModel()
	for _, c in ipairs(Workspace:GetChildren()) do
		if c:IsA("Model") and string.find(string.lower(c.Name), "lobby") then
			return c
		end
	end
	return Workspace:FindFirstChild("SummerLobby") or Workspace:FindFirstChild("Lobby")
end

-- ==========================================
-- FAKE DEAD / LAY DOWN HELPER
-- ==========================================
local function setFakeDeadState(enabled)
	local char = LocalPlayer and LocalPlayer.Character
	local hum = getHumanoid(char)
	local root = getRootPart(char)
	if not char or not hum or not root then return end

	if enabled then
		pcall(function()
			hum.PlatformStand = true
			hum:ChangeState(Enum.HumanoidStateType.Physics)
			root.AssemblyLinearVelocity = Vector3.zero
			root.AssemblyAngularVelocity = Vector3.zero
			root.CFrame = CFrame.new(root.Position - Vector3.new(0, 1.5, 0)) * CFrame.Angles(math.rad(90), 0, 0)
		end)
	else
		pcall(function()
			hum.PlatformStand = false
			hum:ChangeState(Enum.HumanoidStateType.GettingUp)
			root.AssemblyLinearVelocity = Vector3.zero
			root.CFrame = CFrame.new(root.Position + Vector3.new(0, 2.2, 0))
		end)
	end
end

-- ==========================================
-- AUTOFARM ENGINE
-- ==========================================
local AutoFarm = {
	Enabled = false,
	EggEnabled = false,
	BeachBallEnabled = false,
	Mode = "Teleport",
	TeleportDelay = 0,
	MoveSpeed = 50,
	WalkSpeed = 32,
	Connection = nil,
	EggConnection = nil,
	BeachBallConnection = nil,
	CoinCheckInterval = 0.5,
	CoinContainers = {
		"Factory",
		"Hospital3",
		"MilBase",
		"House2",
		"Workplace",
		"Mansion2",
		"BioLab",
		"Hotel",
		"Bank2",
		"PoliceStation",
		"ResearchFacility",
		"Lobby"
	}
}

local function stopAllAutoFarmLoops()
	AutoFarm.Enabled = false
	AutoFarm.EggEnabled = false
	AutoFarm.BeachBallEnabled = false
	Config.AutoFarmEnabled = false
	Config.AutoFarmEgg = false
	Config.AutoFarmBeachBall = false

	if AutoFarm.Connection then
		pcall(task.cancel, AutoFarm.Connection)
		AutoFarm.Connection = nil
	end
	if AutoFarm.EggConnection then
		pcall(task.cancel, AutoFarm.EggConnection)
		AutoFarm.EggConnection = nil
	end
	if AutoFarm.BeachBallConnection then
		pcall(task.cancel, AutoFarm.BeachBallConnection)
		AutoFarm.BeachBallConnection = nil
	end
end

local function isAnyAutoFarmActive()
	return scriptActive and (AutoFarm.Enabled or AutoFarm.EggEnabled or AutoFarm.BeachBallEnabled)
end

local function isCoinBagFull()
	if not Config.BagFullStop then
		return false, 0, 40
	end
	local pg = LocalPlayer and LocalPlayer:FindFirstChild("PlayerGui")
	if not pg then
		return false, 0, 40
	end

	local mainGui = pg:FindFirstChild("MainGUI")
	if mainGui then
		local gameFrame = mainGui:FindFirstChild("Game")
		local coinBags = gameFrame and gameFrame:FindFirstChild("CoinBags")
		if coinBags then
			local container = coinBags:FindFirstChild("Container")
			if container then
				for _, bagType in ipairs({"Coin", "SnowToken", "Egg", "BeachBall", "Candy"}) do
					local bag = container:FindFirstChild(bagType)
					if bag and bag.Visible then
						local fullIcon = bag:FindFirstChild("Full")
						if fullIcon and fullIcon.Visible then
							return true, 40, 40
						end
						local currencyFrame = bag:FindFirstChild("CurrencyFrame")
						local iconFrame = currencyFrame and currencyFrame:FindFirstChild("Icon")
						local coinsLabel = (iconFrame and iconFrame:FindFirstChild("Coins"))
							or (currencyFrame and currencyFrame:FindFirstChild("Coins"))
							or bag:FindFirstChild("Coins", true)
						if coinsLabel and coinsLabel:IsA("TextLabel") then
							local txt = tostring(coinsLabel.Text or "")
							local curStr, maxStr = txt:match("(%d+)%s*/%s*(%d+)")
							if curStr and maxStr then
								local curNum, maxNum = tonumber(curStr), tonumber(maxStr)
								if curNum and maxNum and maxNum > 0 then
									return curNum >= maxNum, curNum, maxNum
								end
							end
						end
					end
				end
			end
		end
	end

	return false, 0, 40
end

local function getFarmTargetOffset()
	if Config.SafeUndergroundFarm then
		return Vector3.new(0, -2.6, 0)
	end
	return Vector3.new(0, 3, 0)
end

local function findNearestCoin()
	local closestCoin = nil
	local shortestDistance = math.huge
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return nil
	end

	local checkedContainers = {}
	local function scanCoinContainer(coinContainer)
		if not coinContainer or checkedContainers[coinContainer] then return end
		checkedContainers[coinContainer] = true
		for _, coin in ipairs(coinContainer:GetChildren()) do
			local cv = coin:FindFirstChild("CoinVisual")
			if cv and not cv:GetAttribute("Collected") and coin:IsA("BasePart") then
				local distance = (humanoidRootPart.Position - coin.Position).Magnitude
				if distance < shortestDistance then
					shortestDistance = distance
					closestCoin = coin
				end
			end
		end
	end

	local activeMap = getActiveMap()
	if activeMap then
		scanCoinContainer(activeMap:FindFirstChild("CoinContainer"))
	end

	for _, containerName in ipairs(AutoFarm.CoinContainers) do
		local container = Workspace:FindFirstChild(containerName)
		if container then
			local coinContainer = ((containerName == "Lobby") and container) or container:FindFirstChild("CoinContainer")
			scanCoinContainer(coinContainer)
		end
	end

	return closestCoin
end

local function findNearestEgg()
	local closestEgg = nil
	local shortestDistance = math.huge
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return nil
	end

	for _, item in ipairs(Workspace:GetDescendants()) do
		if item:IsA("BasePart") and (string.find(string.lower(item.Name), "egg") or string.find(string.lower(item.Name), "rareegg")) then
			local distance = (humanoidRootPart.Position - item.Position).Magnitude
			if distance < shortestDistance then
				shortestDistance = distance
				closestEgg = item
			end
		end
	end
	return closestEgg
end

local function findNearestBeachBall()
	local closestBall = nil
	local shortestDistance = math.huge
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return nil
	end

	for _, item in ipairs(Workspace:GetDescendants()) do
		if item:IsA("BasePart") and (string.find(string.lower(item.Name), "beachball") or string.find(string.lower(item.Name), "beach_ball") or string.find(string.lower(item.Name), "ball")) then
			local distance = (humanoidRootPart.Position - item.Position).Magnitude
			if distance < shortestDistance then
				shortestDistance = distance
				closestBall = item
			end
		end
	end
	return closestBall
end

local function teleportToItem(item)
	if not item or not item.Parent then
		return
	end
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return
	end
	humanoidRootPart.CFrame = CFrame.new(item.Position + getFarmTargetOffset())
	local delaySec = tonumber(Config.AutoFarmTeleportDelay) or AutoFarm.TeleportDelay or 0
	if delaySec > 0 then
		task.wait(delaySec)
	end
end

local function smoothMoveToItem(item)
	if not item or not item.Parent then
		return
	end
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return
	end

	local startTime = tick()
	local startPos = humanoidRootPart.Position
	local endPos = item.Position + getFarmTargetOffset()
	local distance = (startPos - endPos).Magnitude
	local speed = math.max(tonumber(Config.AutoFarmMoveSpeed) or AutoFarm.MoveSpeed or 50, 1)
	local duration = distance / speed

	while (tick() - startTime) < duration and isAnyAutoFarmActive() do
		if not item or not item.Parent then
			break
		end
		local hrp = getRootPart(LocalPlayer and LocalPlayer.Character)
		if not hrp then
			break
		end
		local progress = math.min((tick() - startTime) / duration, 1)
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.CFrame = CFrame.new(startPos:Lerp(endPos, progress))
		task.wait()
	end
end

local function walkToItem(item)
	if not item or not item.Parent then
		return
	end
	local char = LocalPlayer and LocalPlayer.Character
	local humanoid = getHumanoid(char)
	if not humanoid then
		return
	end

	humanoid.WalkSpeed = tonumber(Config.AutoFarmWalkSpeed) or AutoFarm.WalkSpeed or 32
	humanoid:MoveTo(item.Position + Vector3.new(0, 0, 3))
	local startTime = tick()
	while isAnyAutoFarmActive() and (humanoid.MoveDirection.Magnitude > 0) and (tick() - startTime) < 10 do
		if not item or not item.Parent then
			break
		end
		task.wait(0.2)
	end
end

local function moveByMode(item)
	if not item or not item.Parent then
		return
	end
	local mode = Config.AutoFarmMode or AutoFarm.Mode
	if mode == "Teleport" then
		teleportToItem(item)
	elseif mode == "Smooth" then
		smoothMoveToItem(item)
	else
		walkToItem(item)
	end
end

local function collectItem(item)
	if not item or not item.Parent then
		return
	end
	local humanoidRootPart = getRootPart(LocalPlayer and LocalPlayer.Character)
	if not humanoidRootPart then
		return
	end

	if typeof(firetouchinterest) == "function" then
		pcall(function()
			firetouchinterest(humanoidRootPart, item, 0)
			firetouchinterest(humanoidRootPart, item, 1)
		end)
	end
end

local function farmLoop()
	while scriptActive and AutoFarm.Enabled do
		local char = LocalPlayer and LocalPlayer.Character
		local hum = getHumanoid(char)
		if char and hum and hum.Health > 0 and not isFlinging then
			local bagFull = isCoinBagFull()
			if bagFull then
				if Config.BagFullAction == "Reset" then
					hum.Health = 0
					task.wait(2)
				else
					task.wait(1)
				end
			else
				local coin = findNearestCoin()
				if coin then
					moveByMode(coin)
					collectItem(coin)
				else
					task.wait(2)
				end
			end
		end
		task.wait(tonumber(Config.AutoFarmInterval) or AutoFarm.CoinCheckInterval or 0.5)
	end
end

local function eggFarmLoop()
	while scriptActive and AutoFarm.EggEnabled do
		local char = LocalPlayer and LocalPlayer.Character
		local hum = getHumanoid(char)
		if char and hum and hum.Health > 0 and not isFlinging then
			local egg = findNearestEgg()
			if egg then
				moveByMode(egg)
				collectItem(egg)
			else
				task.wait(2)
			end
		end
		task.wait(tonumber(Config.AutoFarmInterval) or AutoFarm.CoinCheckInterval or 0.5)
	end
end

local function beachBallFarmLoop()
	while scriptActive and AutoFarm.BeachBallEnabled do
		local char = LocalPlayer and LocalPlayer.Character
		local hum = getHumanoid(char)
		if char and hum and hum.Health > 0 and not isFlinging then
			local ball = findNearestBeachBall()
			if ball then
				moveByMode(ball)
				collectItem(ball)
			else
				task.wait(2)
			end
		end
		task.wait(tonumber(Config.AutoFarmInterval) or AutoFarm.CoinCheckInterval or 0.5)
	end
end

-- WALL HOP ENGINE
local function findNearbyWallNormal(char, root)
	if not char or not root then return nil end
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	local ignore = {char}
	if espFolder then table.insert(ignore, espFolder) end
	params.FilterDescendantsInstances = ignore
	params.IgnoreWater = true

	local origin = root.Position
	local look = root.CFrame.LookVector
	local flatLook = Vector3.new(look.X, 0, look.Z)
	if flatLook.Magnitude < 0.05 then
		flatLook = Vector3.new(0, 0, -1)
	else
		flatLook = flatLook.Unit
	end
	local rightVec = Vector3.new(-flatLook.Z, 0, flatLook.X)

	local dirs = {
		flatLook,
		-flatLook,
		rightVec,
		-rightVec,
		(flatLook + rightVec).Unit,
		(flatLook - rightVec).Unit,
		(-flatLook + rightVec).Unit,
		(-flatLook - rightVec).Unit
	}

	local bestResult = nil
	local bestDist = 3.8

	for _, d in ipairs(dirs) do
		local hit = Workspace:Raycast(origin, d * 3.8, params)
		if hit and hit.Instance and hit.Instance:IsA("BasePart") and hit.Instance.CanCollide then
			local normal = hit.Normal
			if math.abs(normal.Y) < 0.68 and hit.Distance <= bestDist then
				local flatNormal = Vector3.new(normal.X, 0, normal.Z)
				if flatNormal.Magnitude > 0.01 then
					bestDist = hit.Distance
					bestResult = {
						normal = flatNormal.Unit,
						distance = hit.Distance
					}
				end
			end
		end
	end

	return bestResult
end

local function performWallHop()
	if isFlinging then return false end
	local now = tick()
	if now - lastWallHopTick < 0.14 then return false end

	local char = LocalPlayer.Character
	local root = getRootPart(char)
	local hum = getHumanoid(char)
	if not char or not root or not hum or hum.Health <= 0 then return false end

	local wallInfo = findNearbyWallNormal(char, root)
	if not wallInfo then return false end

	lastWallHopTick = now
	local hopBoost = math.clamp(tonumber(Config.WallHopBoost) or 52, 25, 110)
	local awayDir = wallInfo.normal
	local curVel = root.AssemblyLinearVelocity

	local newHoriz = Vector3.new(curVel.X, 0, curVel.Z) * 0.45 + (awayDir * (hopBoost * 0.65))
	local upVel = math.max(hopBoost, 42)

	pcall(function()
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
		root.AssemblyLinearVelocity = Vector3.new(newHoriz.X, upVel, newHoriz.Z)
		local targetLookPos = root.Position + awayDir + Vector3.new(0, 0.25, 0)
		root.CFrame = CFrame.new(root.Position, targetLookPos)
	end)

	return true
end

local function hasRoleTool(container, roleKind)
	if not container then return false end
	for _, item in ipairs(container:GetChildren()) do
		if item:IsA("Tool") or item:IsA("Folder") then
			local lname = string.lower(item.Name)
			if roleKind == "Murderer" then
				if item.Name == "Knife"
					or string.find(lname, "knife", 1, true)
					or string.find(lname, "blade", 1, true)
					or item:FindFirstChild("KnifeScript")
					or item:FindFirstChild("KnifeLocal") then
					return true
				end
			elseif roleKind == "Sheriff" then
				if item.Name == "Gun"
					or string.find(lname, "gun", 1, true)
					or string.find(lname, "revolver", 1, true)
					or string.find(lname, "pistol", 1, true)
					or item:FindFirstChild("GunScript")
					or item:FindFirstChild("GunLocal") then
					return true
				end
			end
		end
	end
	return false
end

local function getKnifeTool(char)
	local bp = LocalPlayer and LocalPlayer:FindFirstChild("Backpack")
	local containers = {}
	if char then table.insert(containers, char) end
	if bp then table.insert(containers, bp) end

	for _, container in ipairs(containers) do
		for _, item in ipairs(container:GetChildren()) do
			if item:IsA("Tool") then
				local lname = string.lower(item.Name)
				if item.Name == "Knife"
					or string.find(lname, "knife", 1, true)
					or string.find(lname, "blade", 1, true)
					or item:FindFirstChild("KnifeScript")
					or item:FindFirstChild("KnifeLocal") then
					return item, container
				end
			end
		end
	end
	return nil, nil
end

local function getKnifeThrowRemote(knife)
	if not knife then return nil end
	local events = knife:FindFirstChild("Events")
	if events then
		local direct = events:FindFirstChild("KnifeThrown")
		if direct and (direct:IsA("RemoteEvent") or direct:IsA("RemoteFunction")) then
			return direct
		end
		for _, child in ipairs(events:GetDescendants()) do
			if child:IsA("RemoteEvent") or child:IsA("RemoteFunction") then
				local lname = string.lower(child.Name)
				if string.find(lname, "throw", 1, true) or string.find(lname, "knife", 1, true) then
					return child
				end
			end
		end
	end

	local directKnife = knife:FindFirstChild("KnifeThrown", true)
	if directKnife and (directKnife:IsA("RemoteEvent") or directKnife:IsA("RemoteFunction")) then
		return directKnife
	end

	for _, desc in ipairs(knife:GetDescendants()) do
		if (desc:IsA("RemoteEvent") or desc:IsA("RemoteFunction")) and string.find(string.lower(desc.Name), "throw", 1, true) then
			return desc
		end
	end

	return nil
end

local function getKnifeOriginPart(knife, root)
	if knife then
		for _, name in ipairs({"Handle", "Blade", "Part"}) do
			local found = knife:FindFirstChild(name)
			if found and found:IsA("BasePart") then
				return found
			end
		end
		local anyPart = knife:FindFirstChildWhichIsA("BasePart", true)
		if anyPart then
			return anyPart
		end
	end
	return root
end

-- UPGRADED SILENT AIM PREDICTION & TARGET PART RESOLUTION
local function getAimAnchorPart(tChar, tRoot)
	if not tChar then return tRoot end
	local mode = tostring(Config.AimTargetPart or "Head")
	if mode == "Head" then
		local head = tChar:FindFirstChild("Head")
		if head and head:IsA("BasePart") then
			return head
		end
	elseif mode == "Torso" then
		local torso = tChar:FindFirstChild("UpperTorso") or tChar:FindFirstChild("Torso") or tChar:FindFirstChild("LowerTorso")
		if torso and torso:IsA("BasePart") then
			return torso
		end
	end
	return tRoot
end

local function computeAimPos(targetCharOrRoot, originPos)
	if not targetCharOrRoot then return nil end
	local tRoot = targetCharOrRoot:IsA("BasePart") and targetCharOrRoot or getRootPart(targetCharOrRoot)
	local tChar = targetCharOrRoot:IsA("BasePart") and targetCharOrRoot.Parent or targetCharOrRoot
	if not tRoot then return nil end

	local aimPart = getAimAnchorPart(tChar, tRoot) or tRoot
	local basePos = aimPart.Position
	local projSpeed = tonumber(Config.ProjectileSpeed) or 0
	local vel = tRoot.AssemblyLinearVelocity or aimPart.AssemblyLinearVelocity or Vector3.zero

	if vel.Magnitude > 0.25 then
		local startPt = originPos
		if not startPt then
			local myRoot = getRootPart(LocalPlayer and LocalPlayer.Character)
			startPt = myRoot and myRoot.Position or (Camera and Camera.CFrame.Position)
		end
		local dist = startPt and (basePos - startPt).Magnitude or 24
		local effectiveSpeed = (projSpeed > 15) and projSpeed or 240
		local travelTime = math.clamp(dist / effectiveSpeed, 0.015, 0.55)
		local leadVel = Vector3.new(vel.X * 1.08, math.clamp(vel.Y * 0.65, -22, 22), vel.Z * 1.08)
		basePos = basePos + (leadVel * travelTime)
	end

	return basePos
end

local function fireKnifeThrowRemote(remote, originCF, targetPos)
	if not remote or not originCF or not targetPos then return false end
	local targetCF = CFrame.new(targetPos)
	local ok = false

	if remote:IsA("RemoteEvent") then
		ok = pcall(function() remote:FireServer(originCF, targetCF) end)
		if not ok then
			ok = pcall(function() remote:FireServer(originCF, targetPos) end)
		end
		if not ok then
			ok = pcall(function() remote:FireServer(targetCF) end)
		end
	elseif remote:IsA("RemoteFunction") then
		ok = pcall(function() remote:InvokeServer(originCF, targetCF) end)
		if not ok then
			ok = pcall(function() remote:InvokeServer(originCF, targetPos) end)
		end
	end

	return ok
end

local function executeKnifeStrikeOnTarget(knife, root, targetRoot)
	if not knife or not root or not targetRoot then return false end
	local fired = false
	local events = knife:FindFirstChild("Events")
	local handleTouched = events and events:FindFirstChild("HandleTouched")
	local knifeStabbed = events and events:FindFirstChild("KnifeStabbed")

	if handleTouched and handleTouched:IsA("RemoteEvent") then
		if pcall(function() handleTouched:FireServer(targetRoot) end) then
			fired = true
		end
		if knifeStabbed and knifeStabbed:IsA("RemoteEvent") then
			pcall(function() knifeStabbed:FireServer() end)
		end
	end

	local originPart = getKnifeOriginPart(knife, root)
	if originPart and originPart:IsA("BasePart") then
		fireTouch(originPart, targetRoot)
		for _, child in ipairs(targetRoot.Parent and targetRoot.Parent:GetChildren() or {}) do
			if child:IsA("BasePart") then
				fireTouch(originPart, child)
			end
		end
		fired = true
	end

	if knife.Parent == root.Parent then
		pcall(function() knife:Activate() end)
	end

	return fired
end

local function classifyRoleText(val)
	if type(val) ~= "string" or val == "" then return nil end
	local lrole = string.lower(val)
	if string.find(lrole, "murd", 1, true) then
		return "Murderer"
	elseif string.find(lrole, "sher", 1, true) or string.find(lrole, "hero", 1, true) then
		return "Sheriff"
	end
	return nil
end

local function getPlayerRole(p)
	if not p then return "Innocent" end

	if Murder and p.Name == Murder then
		return "Murderer"
	end
	if Sheriff and p.Name == Sheriff then
		return "Sheriff"
	end
	if Hero and p.Name == Hero then
		return "Sheriff"
	end

	local attrRole = classifyRoleText(p:GetAttribute("Role"))
		or classifyRoleText(p:GetAttribute("PlayerRole"))
		or (p.Character and (classifyRoleText(p.Character:GetAttribute("Role")) or classifyRoleText(p.Character:GetAttribute("PlayerRole"))))
	if attrRole then
		return attrRole
	end

	for _, attrName in ipairs({"Role", "PlayerRole", "AssignedRole"}) do
		local objVal = p:FindFirstChild(attrName)
		if objVal and (objVal:IsA("StringValue") or objVal:IsA("ObjectValue")) then
			local r = classifyRoleText(objVal:IsA("StringValue") and objVal.Value or (objVal.Value and objVal.Value.Name))
			if r then return r end
		end
	end

	local bp = p:FindFirstChild("Backpack")
	local char = p.Character
	local starterGear = p:FindFirstChild("StarterGear")

	if hasRoleTool(bp, "Murderer") or hasRoleTool(char, "Murderer") or hasRoleTool(starterGear, "Murderer") then
		return "Murderer"
	end
	if hasRoleTool(bp, "Sheriff") or hasRoleTool(char, "Sheriff") or hasRoleTool(starterGear, "Sheriff") then
		return "Sheriff"
	end

	return "Innocent"
end

local function getRolePlayers()
	local murderer = nil
	local sheriff = nil
	local innocents = {}

	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) then
			local r = getPlayerRole(p)
			if r == "Murderer" then
				murderer = p
			elseif r == "Sheriff" then
				sheriff = p
			else
				table.insert(innocents, p)
			end
		end
	end
	return murderer, sheriff, innocents
end

local function getGunTool(char)
	local bp = LocalPlayer and LocalPlayer:FindFirstChild("Backpack")
	local containers = {}
	if char then table.insert(containers, char) end
	if bp then table.insert(containers, bp) end

	for _, container in ipairs(containers) do
		for _, item in ipairs(container:GetChildren()) do
			if item:IsA("Tool") then
				local lname = string.lower(item.Name)
				if item.Name == "Gun"
					or string.find(lname, "gun", 1, true)
					or string.find(lname, "revolver", 1, true)
					or string.find(lname, "pistol", 1, true)
					or item:FindFirstChild("Shoot")
					or item:FindFirstChild("GunScript")
					or item:FindFirstChild("GunLocal") then
					return item, container
				end
			end
		end
	end
	return nil, nil
end

local function getGunShootRemote(gun)
	if not gun then return nil end
	local direct = gun:FindFirstChild("Shoot")
	if direct and (direct:IsA("RemoteEvent") or direct:IsA("RemoteFunction")) then
		return direct
	end
	for _, desc in ipairs(gun:GetDescendants()) do
		if desc:IsA("RemoteEvent") or desc:IsA("RemoteFunction") then
			local lname = string.lower(desc.Name)
			if string.find(lname, "shoot", 1, true) or string.find(lname, "fire", 1, true) then
				return desc
			end
		end
	end
	return nil
end

local function getGunOriginCFrame(gun, root)
	if gun then
		for _, name in ipairs({"Muzzle", "Barrel", "Handle", "Part"}) do
			local part = gun:FindFirstChild(name)
			if part and part:IsA("BasePart") then
				return part.CFrame
			end
		end
	end
	if root then
		local rayAtt = root:FindFirstChild("GunRaycastAttachment")
		if rayAtt and rayAtt:IsA("Attachment") then
			return rayAtt.WorldCFrame
		end
		return root.CFrame
	end
	return Camera and Camera.CFrame or CFrame.new()
end

local function fireGunAtPosition(gun, root, targetPos)
	if not gun or not targetPos then return false end
	local shootRemote = getGunShootRemote(gun)
	if not shootRemote then return false end
	local originCF = getGunOriginCFrame(gun, root)
	local targetCF = CFrame.new(targetPos)

	if shootRemote:IsA("RemoteEvent") then
		if pcall(function() shootRemote:FireServer(originCF, targetCF) end) then
			return true
		end
		if pcall(function() shootRemote:FireServer(originCF, targetPos) end) then
			return true
		end
		if pcall(function() shootRemote:FireServer(targetCF) end) then
			return true
		end
	elseif shootRemote:IsA("RemoteFunction") then
		if pcall(function() shootRemote:InvokeServer(originCF, targetCF) end) then
			return true
		end
		if pcall(function() shootRemote:InvokeServer(originCF, targetPos) end) then
			return true
		end
	end
	return false
end

-- AIMBOT ONLY TARGETS ALIVE MURDERER
local function getMurdererAimTarget()
	local murderer = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Murderer" then
			murderer = p
			break
		end
	end
	if not murderer or not murderer.Character then return nil end

	local mRoot = getRootPart(murderer.Character)
	if not mRoot then return nil end

	if Config.ShowFOV and Camera then
		local screenPos, onScreen = Camera:WorldToViewportPoint(mRoot.Position)
		if not onScreen then
			return nil
		end
		local center = Vector2.new(Camera.ViewportSize.X * 0.5, Camera.ViewportSize.Y * 0.5)
		if (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude > Config.FOVRadius then
			return nil
		end
	end

	return murderer
end

local function getClosestGunTarget(preferMurderer)
	local murderer = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Murderer" then
			murderer = p
			break
		end
	end

	if preferMurderer and murderer and murderer.Character then
		local mRoot = getRootPart(murderer.Character)
		if mRoot then
			if not Config.ShowFOV or not Camera then
				return murderer
			end
			local screenPos, onScreen = Camera:WorldToViewportPoint(mRoot.Position)
			if onScreen then
				local center = Vector2.new(Camera.ViewportSize.X * 0.5, Camera.ViewportSize.Y * 0.5)
				if (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude <= Config.FOVRadius then
					return murderer
				end
			end
		end
	end

	if not Camera then return murderer end
	local center = Vector2.new(Camera.ViewportSize.X * 0.5, Camera.ViewportSize.Y * 0.5)
	local bestTarget = nil
	local bestScreenDist = math.huge

	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and p.Character then
			local tRoot = getRootPart(p.Character)
			if tRoot then
				local screenPos, onScreen = Camera:WorldToViewportPoint(tRoot.Position)
				if onScreen then
					local sDist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
					if (not Config.ShowFOV or sDist <= Config.FOVRadius) and sDist < bestScreenDist then
						bestScreenDist = sDist
						bestTarget = p
					end
				end
			end
		end
	end

	return bestTarget or murderer
end

local function getGunDrop()
	local gd = Workspace:FindFirstChild("GunDrop")
	if gd then return gd end
	local map = getActiveMap()
	if map then
		gd = map:FindFirstChild("GunDrop")
		if gd then return gd end
	end
	for _, c in ipairs(Workspace:GetChildren()) do
		if c.Name == "GunDrop" then
			return c
		end
	end
	return Workspace:FindFirstChild("GunDrop", true)
end

local function getGunDropPart(drop)
	if not drop then return nil end
	if drop:IsA("BasePart") then
		return drop
	end
	if drop:IsA("Model") or drop:IsA("Folder") or drop:IsA("Tool") then
		local p = drop:FindFirstChild("GunDrop") or drop:FindFirstChild("Handle") or drop.PrimaryPart or drop:FindFirstChildWhichIsA("BasePart")
		if p and p:IsA("BasePart") then
			return p
		end
		for _, desc in ipairs(drop:GetDescendants()) do
			if desc:IsA("BasePart") then
				return desc
			end
		end
	end
	return nil
end

local function interactWithGunDrop(gunPart, gunObj)
	if not gunPart then return end
	local char = LocalPlayer.Character
	if not char then return end
	local root = getRootPart(char)
	if not root then return end

	local prompt = (gunObj and gunObj:FindFirstChildOfClass("ProximityPrompt"))
		or gunPart:FindFirstChildOfClass("ProximityPrompt")
		or (gunObj and gunObj:FindFirstChildWhichIsA("ProximityPrompt", true))
	if prompt and fireproximityprompt then
		pcall(fireproximityprompt, prompt)
	end

	fireTouch(root, gunPart)
	local rHand = char:FindFirstChild("RightHand") or char:FindFirstChild("Right Arm")
	if rHand then
		fireTouch(rHand, gunPart)
	end
end

-- Forward UI & Action references
local isSyncingUI = false
local SyncUIWithConfig = function() end
local RefreshFlingPlayerList = function() end
local RefreshTeleportPlayerBanners = function() end
local UpdateTeleportPlayerBannerStats = function() end
local ctrls = {}

local SendNotification = function(title, text, duration)
	pcall(function()
		game:GetService("StarterGui"):SetCore("SendNotification", {
			Title = title or "Kerr Hub V 2.0",
			Text = text or "",
			Duration = duration or 3
		})
	end)
end

-- CUSTOM MM2 ESP SYSTEM
local function CreateDrawings(player)
	if ESPDrawings[player] then return end

	local box = safeDrawingNew("Square")
	if box then
		box.Visible = false
		box.Color = Color3.new(1, 1, 1)
		box.Thickness = 1
		box.Filled = false
	end

	local hpBg = safeDrawingNew("Line")
	if hpBg then
		hpBg.Visible = false
		hpBg.Color = Color3.fromRGB(15, 15, 20)
		hpBg.Thickness = 3
	end

	local hpBar = safeDrawingNew("Line")
	if hpBar then
		hpBar.Visible = false
		hpBar.Color = Color3.fromRGB(80, 240, 120)
		hpBar.Thickness = 1.6
	end

	local nameTag = safeDrawingNew("Text")
	if nameTag then
		nameTag.Visible = false
		nameTag.Color = Color3.new(1, 1, 1)
		nameTag.Size = 15
		nameTag.Center = true
		nameTag.Outline = true
	end

	local tracer = safeDrawingNew("Line")
	if tracer then
		tracer.Visible = false
		tracer.Color = Color3.new(1, 1, 1)
		tracer.Thickness = 1
	end

	ESPDrawings[player] = {
		Box = box,
		HealthBg = hpBg,
		HealthBar = hpBar,
		Name = nameTag,
		Tracer = tracer
	}
end

local function DestroyDrawings(player)
	local drawings = ESPDrawings[player]
	if not drawings then return end
	safeRemoveDrawing(drawings.Box)
	safeRemoveDrawing(drawings.HealthBg)
	safeRemoveDrawing(drawings.HealthBar)
	safeRemoveDrawing(drawings.Name)
	safeRemoveDrawing(drawings.Tracer)
	ESPDrawings[player] = nil
end

local function HideDrawings(player)
	local drawings = ESPDrawings[player]
	if not drawings then return end
	if drawings.Box then drawings.Box.Visible = false end
	if drawings.HealthBg then drawings.HealthBg.Visible = false end
	if drawings.HealthBar then drawings.HealthBar.Visible = false end
	if drawings.Name then drawings.Name.Visible = false end
	if drawings.Tracer then drawings.Tracer.Visible = false end
end

local function GetOrCreateHighlight(player)
	if player == LocalPlayer or not player.Character then
		return nil
	end
	local existing = player.Character:FindFirstChild("MM2_ESP_Highlight")
	if existing then
		return existing
	end
	local highlight = Instance.new("Highlight")
	highlight.Name = "MM2_ESP_Highlight"
	highlight.Adornee = player.Character
	highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	highlight.Enabled = false
	highlight.Parent = player.Character
	return highlight
end

local function SetGunDropHighlight(gunDrop, enabled)
	if not gunDrop then return end
	local existing = gunDrop:FindFirstChild("GunDropHighlight")
	if enabled then
		if not existing then
			local highlight = Instance.new("Highlight")
			highlight.Name = "GunDropHighlight"
			highlight.FillColor = Color3.fromRGB(255, 215, 0)
			highlight.OutlineColor = Color3.fromRGB(255, 165, 0)
			highlight.Adornee = gunDrop
			highlight.Parent = gunDrop
		end
	elseif existing then
		existing:Destroy()
	end
end

local function UpdateGunDropESP()
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" then
			SetGunDropHighlight(obj, Config.GunDropESP)
		end
	end
end

local function RemoveAllESP()
	for _, player in ipairs(Players:GetPlayers()) do
		if player.Character then
			local h = player.Character:FindFirstChild("MM2_ESP_Highlight")
			if h then h:Destroy() end
		end
		HideDrawings(player)
	end
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" then
			SetGunDropHighlight(obj, false)
		end
	end
	clearCoinESP()
end

local function UpdateRolesESP()
	local remote = ReplicatedStorage:FindFirstChild("GetPlayerData", true)
	if not remote or not remote:IsA("RemoteFunction") then
		return
	end

	local ok, result = pcall(function()
		return remote:InvokeServer()
	end)

	if ok and type(result) == "table" then
		roles = result
		local foundMurder, foundSheriff, foundHero = nil, nil, nil

		for name, data in pairs(roles) do
			if type(data) == "table" then
				if data.Role == "Murderer" then
					foundMurder = name
				elseif data.Role == "Sheriff" then
					foundSheriff = name
				elseif data.Role == "Hero" then
					foundHero = name
				end
			end
		end

		Murder = foundMurder
		Sheriff = foundSheriff
		Hero = foundHero

		if Config.ESPAlerts and Murder and KnownMurderer ~= Murder then
			KnownMurderer = Murder
			SendNotification("Murderer Detected", Murder .. " is the Murderer!", 6)
		elseif not Murder then
			KnownMurderer = nil
		end
	end
end

local function GetESPColorAndState(player)
	local anyVisual = Config.HighlightIESP or Config.NameESP or Config.BoxESP or Config.HealthBarESP or Config.TracerESP
	if not anyVisual then
		return false, nil
	end

	local alive = isPlayerAlive(player)
	if not alive then
		return false, nil
	end

	local sheriffPlayer = Sheriff and Players:FindFirstChild(Sheriff) or nil
	local sheriffAlive = sheriffPlayer and isPlayerAlive(sheriffPlayer) or false

	if player.Name == Murder then
		return true, Color3.fromRGB(255, 0, 0)
	elseif player.Name == Sheriff then
		return true, Color3.fromRGB(0, 100, 255)
	elseif player.Name == Hero and not sheriffAlive then
		return true, Color3.fromRGB(255, 250, 0)
	else
		return true, Color3.fromRGB(0, 255, 0)
	end
end

local function UpdateESPVisuals()
	local cam = Workspace.CurrentCamera
	if not cam then return end
	local myRoot = getRootPart(LocalPlayer and LocalPlayer.Character)

	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= LocalPlayer and player.Character then
			local shouldShow, color = GetESPColorAndState(player)
			local wantsHighlightI = shouldShow and Config.HighlightIESP

			local highlight = player.Character:FindFirstChild("MM2_ESP_Highlight")
			if wantsHighlightI then
				highlight = highlight or GetOrCreateHighlight(player)
				if highlight then
					highlight.FillColor = color
					highlight.OutlineColor = color
					highlight.Enabled = true
				end
			elseif highlight then
				highlight.Enabled = false
			end

			if not ESPDrawings[player] then
				CreateDrawings(player)
			end

			local drawings = ESPDrawings[player]
			if drawings then
				local root = player.Character:FindFirstChild("HumanoidRootPart")
				local head = player.Character:FindFirstChild("Head")
				local hum = getHumanoid(player.Character)
				if shouldShow and root and head and (Config.BoxESP or Config.HealthBarESP or Config.NameESP or Config.TracerESP) then
					local rootPos, onScreen = cam:WorldToViewportPoint(root.Position)
					local headPos = cam:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
					local legPos = cam:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))

					if onScreen and rootPos.Z > 0 then
						local topY = math.min(headPos.Y, legPos.Y)
						local botY = math.max(headPos.Y, legPos.Y)
						local height = math.max(8, botY - topY)
						local width = math.max(6, height * 0.6)
						local boxX = rootPos.X - width / 2

						if Config.BoxESP and drawings.Box then
							drawings.Box.Size = Vector2.new(width, height)
							drawings.Box.Position = Vector2.new(boxX, topY)
							drawings.Box.Color = color
							drawings.Box.Visible = true
						elseif drawings.Box then
							drawings.Box.Visible = false
						end

						if Config.HealthBarESP and drawings.HealthBar and drawings.HealthBg and hum then
							local maxHp = math.max(hum.MaxHealth, 1)
							local hpFrac = math.clamp(hum.Health / maxHp, 0, 1)
							local barX = boxX - 4
							drawings.HealthBg.From = Vector2.new(barX, topY)
							drawings.HealthBg.To = Vector2.new(barX, topY + height)
							drawings.HealthBg.Visible = true

							drawings.HealthBar.From = Vector2.new(barX, topY + height)
							drawings.HealthBar.To = Vector2.new(barX, topY + height - (height * hpFrac))
							drawings.HealthBar.Color = Color3.fromRGB(
								math.floor(255 * (1 - hpFrac)),
								math.floor(235 * hpFrac),
								80
							)
							drawings.HealthBar.Visible = true
						else
							if drawings.HealthBg then drawings.HealthBg.Visible = false end
							if drawings.HealthBar then drawings.HealthBar.Visible = false end
						end

						if Config.NameESP and drawings.Name then
							local distSuffix = ""
							if myRoot then
								distSuffix = " [" .. tostring(math.floor((myRoot.Position - root.Position).Magnitude)) .. "m]"
							end
							local weaponTag = ""
							if hasRoleTool(player.Character, "Murderer") then
								weaponTag = " [KNIFE]"
							elseif hasRoleTool(player.Character, "Sheriff") then
								weaponTag = " [GUN]"
							end
							drawings.Name.Text = player.Name .. distSuffix .. weaponTag
							drawings.Name.Position = Vector2.new(headPos.X, headPos.Y - 20)
							drawings.Name.Color = color
							drawings.Name.Visible = true
						elseif drawings.Name then
							drawings.Name.Visible = false
						end

						if Config.TracerESP and drawings.Tracer then
							drawings.Tracer.From = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y)
							drawings.Tracer.To = Vector2.new(rootPos.X, rootPos.Y)
							drawings.Tracer.Color = color
							drawings.Tracer.Visible = true
						elseif drawings.Tracer then
							drawings.Tracer.Visible = false
						end
					else
						HideDrawings(player)
					end
				else
					HideDrawings(player)
				end
			end
		end
	end
end

local function updateCoinBillboard(id, adornee, text, color)
	if not espFolder then return nil end
	local bb = trackedCoinESP[id]
	if not bb or not bb.Parent then
		bb = Instance.new("BillboardGui")
		bb.Name = id
		bb.Size = UDim2.new(0, 140, 0, 22)
		bb.StudsOffset = Vector3.new(0, 1.2, 0)
		bb.AlwaysOnTop = true
		bb.MaxDistance = Config.ESPDistanceMax
		bb.Adornee = adornee
		bb.Parent = espFolder

		local tag = Instance.new("TextLabel")
		tag.Name = "Tag"
		tag.Size = UDim2.new(1, 0, 1, 0)
		tag.BackgroundTransparency = 1
		tag.Font = Enum.Font.GothamBold
		tag.TextSize = 11
		tag.TextColor3 = color
		tag.TextStrokeTransparency = 0.2
		tag.TextStrokeColor3 = Color3.fromRGB(10, 8, 12)
		tag.Parent = bb

		trackedCoinESP[id] = bb
	end
	bb.Adornee = adornee
	bb.MaxDistance = Config.ESPDistanceMax
	local tag = bb:FindFirstChild("Tag")
	if tag then
		tag.Text = text
		tag.TextColor3 = color
	end
	return bb
end

local roundRolesAnnouncedThisRound = false
local roundAlertTaskRunning = false

local function announceRoundStartRoles()
	if roundRolesAnnouncedThisRound or roundAlertTaskRunning then return end
	roundAlertTaskRunning = true

	task.spawn(function()
		local murderer, sheriff
		for _ = 1, 10 do
			UpdateRolesESP()
			murderer, sheriff = getRolePlayers()
			if murderer or sheriff then
				break
			end
			task.wait(0.25)
		end

		murderer, sheriff = getRolePlayers()
		roundAlertTaskRunning = false
		roundRolesAnnouncedThisRound = true

		local mName = murderer and murderer.Name or "Unknown"
		local sName = sheriff and sheriff.Name or "Unknown"

		if Config.RoleReveals then
			SendNotification("Round Started", "Murderer: " .. mName .. " | Sheriff: " .. sName, 5)
		end
	end)
end

local Actions = {}

function Actions.PlayEmote(id, name)
	local c = LocalPlayer and LocalPlayer.Character
	if not c then
		SendNotification("Emotes", "Character not ready.", 2)
		return
	end
	local h = c:FindFirstChildOfClass("Humanoid")
	if not h or h.Health <= 0 then
		SendNotification("Emotes", "Humanoid not ready.", 2)
		return
	end
	local an = h:FindFirstChildOfClass("Animator")
	if not an then
		an = Instance.new("Animator")
		an.Parent = h
	end

	stopCurrentEmote()

	local anim = Instance.new("Animation")
	anim.AnimationId = "rbxassetid://" .. tostring(id)
	local ok, track = pcall(function()
		return an:LoadAnimation(anim)
	end)
	pcall(function() anim:Destroy() end)

	if ok and track then
		track.Priority = Enum.AnimationPriority.Action
		track.Looped = true
		track:Play(0.1)
		currentEmoteTrack = track
		bindEmoteAutoStop(h)
		if name then
			SendNotification("Emotes", "Playing: " .. tostring(name), 2)
		end
	else
		SendNotification("Emotes", "Failed to load animation.", 2)
	end
end

function Actions.StopEmote()
	stopCurrentEmote()
	SendNotification("Emotes", "Stopped emote.", 1.6)
end

function Actions.GetGun()
	local char = LocalPlayer and LocalPlayer.Character
	local root = getRootPart(char)
	if not char or not root then
		SendNotification("Get Gun", "Character not ready.", 2)
		return
	end

	local dropObj = getGunDrop()
	local gunDropPart = getGunDropPart(dropObj)
	if not gunDropPart then
		SendNotification("Get Gun", "No dropped gun found on map.", 2)
		return
	end

	interactWithGunDrop(gunDropPart, dropObj)
	local dist = math.floor((root.Position - gunDropPart.Position).Magnitude)
	SendNotification("Get Gun", "Attempted remote grab (" .. tostring(dist) .. "m away)!", 2)
end

function Actions.AnnounceRolesInChat()
	UpdateRolesESP()
	local murderer, sheriff = getRolePlayers()
	local mName = murderer and murderer.Name or "Unknown"
	local sName = sheriff and sheriff.Name or "Unknown"
	local msg = "[Kerr Hub] Murderer: " .. mName .. " | Sheriff: " .. sName

	local sent = false
	pcall(function()
		if TextChatService and TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
			local channels = TextChatService:FindFirstChild("TextChannels")
			local general = channels and (channels:FindFirstChild("RBXGeneral") or channels:FindFirstChildWhichIsA("TextChannel"))
			if general then
				general:SendAsync(msg)
				sent = true
			end
		end
	end)

	if not sent then
		pcall(function()
			local chatEvents = ReplicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
			local sayReq = chatEvents and chatEvents:FindFirstChild("SayMessageRequest")
			if sayReq then
				sayReq:FireServer(msg, "All")
				sent = true
			end
		end)
	end

	if sent then
		SendNotification("Chat Announcer", "Posted roles to public chat!", 2.5)
	else
		SendNotification("Chat Announcer", "Chat remote unavailable in this server.", 2.5)
	end
end

function Actions.KillMurder()
	if isKillAllRunning then
		SendNotification("Kill Murder", "Attack already running...", 1.5)
		return
	end

	local char = LocalPlayer.Character
	local hum = getHumanoid(char)
	local root = getRootPart(char)
	if not char or not hum or not root or hum.Health <= 0 then
		SendNotification("Kill Murder", "Character not ready.", 2)
		return
	end

	local knife = getKnifeTool(char)
	if not knife then
		SendNotification("Kill Murder", "No knife found in inventory.", 2)
		return
	end

	local murderer = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Murderer" then
			murderer = p
			break
		end
	end

	if not murderer or not murderer.Character then
		SendNotification("Kill Murder", "Murderer not found or dead.", 2)
		return
	end

	isKillAllRunning = true
	task.spawn(function()
		local hitCount = 0
		local deadline = tick() + 0.85
		while tick() < deadline do
			local cNow = LocalPlayer.Character
			local hNow = getHumanoid(cNow)
			local rNow = getRootPart(cNow)
			local mRoot = murderer.Character and getRootPart(murderer.Character)
			local kNow = getKnifeTool(cNow)
			if not cNow or not hNow or not rNow or hNow.Health <= 0 or not kNow or not mRoot or not isPlayerAlive(murderer) then
				break
			end
			if executeKnifeStrikeOnTarget(kNow, rNow, mRoot) then
				hitCount = hitCount + 1
			end
			task.wait(0.06)
		end
		isKillAllRunning = false
		SendNotification("Kill Murder", hitCount > 0 and ("Struck Murderer (" .. tostring(hitCount) .. "x).") or "Could not strike Murderer.", 2)
	end)
end

function Actions.KillSheriff()
	if isKillAllRunning then
		SendNotification("Kill Sheriff", "Attack already running...", 1.5)
		return
	end

	local char = LocalPlayer.Character
	local hum = getHumanoid(char)
	local root = getRootPart(char)
	if not char or not hum or not root or hum.Health <= 0 then
		SendNotification("Kill Sheriff", "Character not ready.", 2)
		return
	end

	local knife = getKnifeTool(char)
	if not knife then
		SendNotification("Kill Sheriff", "No knife found in inventory.", 2)
		return
	end

	local sheriff = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Sheriff" then
			sheriff = p
			break
		end
	end

	if not sheriff or not sheriff.Character then
		SendNotification("Kill Sheriff", "Sheriff not found or dead.", 2)
		return
	end

	isKillAllRunning = true
	task.spawn(function()
		local hitCount = 0
		local deadline = tick() + 0.85
		while tick() < deadline do
			local cNow = LocalPlayer.Character
			local hNow = getHumanoid(cNow)
			local rNow = getRootPart(cNow)
			local sRoot = sheriff.Character and getRootPart(sheriff.Character)
			local kNow = getKnifeTool(cNow)
			if not cNow or not hNow or not rNow or hNow.Health <= 0 or not kNow or not sRoot or not isPlayerAlive(sheriff) then
				break
			end
			if executeKnifeStrikeOnTarget(kNow, rNow, sRoot) then
				hitCount = hitCount + 1
			end
			task.wait(0.06)
		end
		isKillAllRunning = false
		SendNotification("Kill Sheriff", hitCount > 0 and ("Struck Sheriff (" .. tostring(hitCount) .. "x).") or "Could not strike Sheriff.", 2)
	end)
end

function Actions.KillAll()
	if isKillAllRunning then
		SendNotification("Kill All", "Kill pass already running...", 1.5)
		return
	end

	local char = LocalPlayer.Character
	local hum = getHumanoid(char)
	local root = getRootPart(char)
	if not char or not hum or not root or hum.Health <= 0 then
		Config.KillAll1s = false
		if ctrls.KillAll1s then ctrls.KillAll1s.Set(false, true) end
		SendNotification("Kill All", "Character not ready.", 2)
		return
	end

	local knife = getKnifeTool(char)
	if not knife then
		Config.KillAll1s = false
		if ctrls.KillAll1s then ctrls.KillAll1s.Set(false, true) end
		SendNotification("Kill All", "No knife found in inventory.", 2)
		return
	end

	isKillAllRunning = true
	task.spawn(function()
		local hitCount = 0
		local deadline = tick() + 1.0

		local targets = {}
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer and isPlayerAlive(p) and p.Character then
				local tRoot = getRootPart(p.Character)
				if tRoot then
					table.insert(targets, {player = p, root = tRoot})
				end
			end
		end

		table.sort(targets, function(a, b)
			local ra = getPlayerRole(a.player)
			local rb = getPlayerRole(b.player)
			local pa = (ra == "Sheriff" and 1) or (ra == "Murderer" and 2) or 3
			local pb = (rb == "Sheriff" and 1) or (rb == "Murderer" and 2) or 3
			if pa ~= pb then return pa < pb end
			return (root.Position - a.root.Position).Magnitude < (root.Position - b.root.Position).Magnitude
		end)

		local passes = 0
		while tick() < deadline and passes < 3 do
			passes = passes + 1
			local cNow = LocalPlayer.Character
			local hNow = getHumanoid(cNow)
			local rNow = getRootPart(cNow)
			if not cNow or not hNow or not rNow or hNow.Health <= 0 then break end

			local activeKnife = getKnifeTool(cNow)
			if not activeKnife then break end

			for _, entry in ipairs(targets) do
				if tick() >= deadline then break end
				local tRoot = entry.root
				if tRoot and tRoot.Parent and isPlayerAlive(entry.player) then
					if executeKnifeStrikeOnTarget(activeKnife, rNow, tRoot) then
						hitCount = hitCount + 1
					end
				end
			end

			if tick() < deadline and passes < 3 then
				task.wait(0.06)
			end
		end

		isKillAllRunning = false
		Config.KillAll1s = false
		if ctrls.KillAll1s then
			ctrls.KillAll1s.Set(false, true)
		end

		if hitCount > 0 then
			SendNotification("Kill All", "Struck " .. tostring(hitCount) .. " hits across targets.", 2)
		else
			SendNotification("Kill All", "No targets or knife remotes triggered.", 2)
		end
	end)
end

-- SILENT AIM TARGET FINDER & NAMECALL HOOK
local silentAimHookEnabled = true

local function getPredictedTargetPos(targetPlayer, usePrediction, usePingComp)
	if not targetPlayer or not targetPlayer.Character then
		return nil
	end

	local tRoot = getRootPart(targetPlayer.Character)
	if not tRoot then
		return nil
	end

	local aimPos = tRoot.Position
	if usePrediction then
		local leadTime = usePingComp and 0.16 or 0.12
		aimPos = aimPos + (tRoot.AssemblyLinearVelocity * leadTime)
	end

	return aimPos
end

local function getSilentAimTarget(roleFilter, fovRadius, useFOV)
	local char = LocalPlayer.Character
	local root = getRootPart(char)
	if not root then
		return nil
	end

	local mousePos = UserInputService:GetMouseLocation()
	local bestScreenTarget = nil
	local bestScreenDist = math.huge

	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and p.Character then
			if not roleFilter or getPlayerRole(p) == roleFilter then
				local tRoot = getRootPart(p.Character)
				if tRoot then
					local screenPos, onScreen = Camera:WorldToViewportPoint(tRoot.Position)
					if onScreen then
						local dist2D = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
						if (not useFOV or dist2D <= fovRadius) and dist2D < bestScreenDist then
							bestScreenDist = dist2D
							bestScreenTarget = p
						end
					end
				end
			end
		end
	end

	if bestScreenTarget then
		return bestScreenTarget
	end

	local bestWorldTarget = nil
	local bestWorldDist = math.huge
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and p.Character then
			if not roleFilter or getPlayerRole(p) == roleFilter then
				local tRoot = getRootPart(p.Character)
				if tRoot then
					local dist3D = (root.Position - tRoot.Position).Magnitude
					if dist3D < bestWorldDist then
						bestWorldDist = dist3D
						bestWorldTarget = p
					end
				end
			end
		end
	end

	return bestWorldTarget
end

if hookmetamethod and getnamecallmethod then
	local oldNamecall
	oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
		local method = getnamecallmethod()

		if silentAimHookEnabled and not checkcaller() and method == "FireServer" then
			if self.Name == "Shoot" and Config.SilentAim then
				local args = { ... }
				local target = getSilentAimTarget("Murderer", Config.FOVRadius, Config.ShowFOV)
				local aimPos = getPredictedTargetPos(target, Config.AimPrediction ~= false, Config.PingComp == true)
				if aimPos then
					args[2] = CFrame.new(aimPos)
					if setnamecallmethod then
						setnamecallmethod("FireServer")
					end
					return oldNamecall(self, unpack(args))
				end
			elseif self.Name == "KnifeThrown" and (Config.KnifeSilentAim or Config.SilentAim) then
				local args = { ... }
				local target = getSilentAimTarget(nil, Config.FOVRadius, Config.ShowFOV)
				local aimPos = getPredictedTargetPos(target, Config.AimPrediction ~= false, Config.PingComp == true)
				if aimPos then
					args[2] = CFrame.new(aimPos)
					if setnamecallmethod then
						setnamecallmethod("FireServer")
					end
					return oldNamecall(self, unpack(args))
				end
			end
		end

		if setnamecallmethod then
			setnamecallmethod(method)
		end
		return oldNamecall(self, ...)
	end))
end

function Actions.CopyDiscordInvite()
	if setclipboard then
		pcall(setclipboard, DISCORD_INVITE)
		SendNotification("Discord", "Copied Discord invite: " .. DISCORD_INVITE, 3)
	else
		print("Kerr Hub Discord: " .. DISCORD_INVITE)
		SendNotification("Discord", DISCORD_INVITE, 4)
	end
end

function Actions.ResetDefaults()
	stopAllAutoFarmLoops()
	stopCurrentEmote()
	if Config.FakeDead then
		setFakeDeadState(false)
	end
	isFlinging = false
	flingStartedAt = 0
	for k, v in pairs(DefaultConfig) do
		Config[k] = v
	end
	emoteAutoStop = Config.EmoteAutoStop
	AutoFarm.Mode = Config.AutoFarmMode
	AutoFarm.TeleportDelay = Config.AutoFarmTeleportDelay
	AutoFarm.MoveSpeed = Config.AutoFarmMoveSpeed
	AutoFarm.WalkSpeed = Config.AutoFarmWalkSpeed
	AutoFarm.CoinCheckInterval = Config.AutoFarmInterval
	setFreeXRayEnabled(false)
	stopFlyPhysics()
	UpdateGunDropESP()
	UpdateESPVisuals()
	SyncUIWithConfig()
	AutoSaveConfig()
	SendNotification("Reset Defaults", "Settings reset to defaults!", 2)
end

function Actions.TeleportToPlayer(targetPlayer)
	if not targetPlayer or targetPlayer == LocalPlayer then
		SendNotification("Teleport", "Invalid target player.", 2)
		return
	end
	local root = getRootPart(LocalPlayer.Character)
	local tRoot = targetPlayer.Character and getRootPart(targetPlayer.Character)
	if root and tRoot then
		root.CFrame = tRoot.CFrame * CFrame.new(0, 0, 4)
		SendNotification("Teleport", "Teleported to " .. targetPlayer.Name .. " [" .. getPlayerRole(targetPlayer) .. "]", 2)
	else
		SendNotification("Teleport", targetPlayer.Name .. " has no active character.", 2)
	end
end

function Actions.TeleportToMurderer()
	local murderer = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Murderer" then
			murderer = p
			break
		end
	end
	local root = getRootPart(LocalPlayer.Character)
	if murderer and murderer.Character and root then
		local mRoot = getRootPart(murderer.Character)
		if mRoot then
			root.CFrame = mRoot.CFrame * CFrame.new(0, 0, 4)
			SendNotification("Teleport Murderer", "Teleported to Murderer (" .. murderer.Name .. ")", 2)
		end
	else
		SendNotification("Teleport Murderer", "Murderer not found or deceased.", 2)
	end
end

function Actions.TeleportToSheriff()
	local sheriff = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Sheriff" then
			sheriff = p
			break
		end
	end
	local root = getRootPart(LocalPlayer.Character)
	if sheriff and sheriff.Character and root then
		local sRoot = getRootPart(sheriff.Character)
		if sRoot then
			root.CFrame = sRoot.CFrame * CFrame.new(0, 0, 4)
			SendNotification("Teleport Sheriff", "Teleported to Sheriff (" .. sheriff.Name .. ")", 2)
		end
	else
		SendNotification("Teleport Sheriff", "Sheriff not found or deceased.", 2)
	end
end

function Actions.TeleportToActiveMap()
	local map = getActiveMap()
	local root = getRootPart(LocalPlayer.Character)
	if map and root then
		local spawns = map:FindFirstChild("Spawns")
		if spawns and #spawns:GetChildren() > 0 then
			local sp = spawns:GetChildren()[1]
			if sp:IsA("BasePart") then
				root.CFrame = sp.CFrame * CFrame.new(0, 3, 0)
			end
		else
			local p = map:FindFirstChildWhichIsA("BasePart")
			if p then root.CFrame = p.CFrame * CFrame.new(0, 5, 0) end
		end
		SendNotification("Teleport Map", "Teleported to " .. map.Name, 2)
	else
		SendNotification("Teleport Map", "No active map currently found.", 2)
	end
end

function Actions.TeleportToLobby()
	local lobby = getLobbyModel()
	local root = getRootPart(LocalPlayer.Character)
	if lobby and root then
		local p = lobby:FindFirstChild("Spawns") or lobby:FindFirstChildWhichIsA("BasePart")
		if p then
			local targetPart = p:IsA("Model") and p:FindFirstChildWhichIsA("BasePart") or p
			if targetPart and targetPart:IsA("BasePart") then
				root.CFrame = targetPart.CFrame * CFrame.new(0, 3, 0)
			end
		end
		SendNotification("Teleport Lobby", "Teleported to Lobby", 2)
	end
end

-- UPGRADED FLING ENGINE V6
local function cleanupFlingMovers(root)
	if not root then return end
	for _, obj in ipairs(root:GetChildren()) do
		if obj:IsA("BodyMover") or obj:IsA("Constraint") then
			if obj.Name == "FlingTorque" or obj.Name == "FlingVelocity" then
				pcall(function() obj:Destroy() end)
			end
		end
	end
end

local function refreshFlingOwnership()
	if sethiddenproperty then
		pcall(sethiddenproperty, LocalPlayer, "SimulationRadius", math.huge)
		pcall(sethiddenproperty, LocalPlayer, "MaxSimulationRadius", math.huge)
	end
	if setsimulationradius then
		pcall(setsimulationradius, math.huge, math.huge)
	end
end

local function ensureTargetCollidable(tChar, tRoot)
	if not tChar then return end
	for _, tPart in ipairs(tChar:GetDescendants()) do
		if tPart:IsA("BasePart") then
			if tPart == tRoot
				or tPart.Name == "Torso"
				or tPart.Name == "UpperTorso"
				or tPart.Name == "LowerTorso"
				or tPart.Name == "Head"
				or tPart.Name == "Left Arm"
				or tPart.Name == "Right Arm"
				or tPart.Name == "Left Leg"
				or tPart.Name == "Right Leg"
				or tPart.Name == "LeftUpperLeg"
				or tPart.Name == "RightUpperLeg" then
				pcall(function()
					tPart.CanCollide = true
					tPart.Anchored = false
				end)
			end
		end
	end
end

local function touchTargetBodyParts(root, tChar, tRoot)
	if not root or not tChar then return end
	if tRoot and tRoot:IsA("BasePart") then
		fireTouch(root, tRoot)
	end
	for _, partName in ipairs({"Torso", "UpperTorso", "LowerTorso", "Head", "Left Leg", "Right Leg"}) do
		local p = tChar:FindFirstChild(partName)
		if p and p:IsA("BasePart") then
			fireTouch(root, p)
		end
	end
end

local function flingCharacter(targetPlayerOrChar)
	if isFlinging and (tick() - flingStartedAt) > 3.0 then
		isFlinging = false
	end
	if isFlinging then return end

	local targetPlayer = nil
	local initialTargetChar = nil
	if typeof(targetPlayerOrChar) == "Instance" and targetPlayerOrChar:IsA("Player") then
		targetPlayer = targetPlayerOrChar
		initialTargetChar = targetPlayer.Character
	elseif typeof(targetPlayerOrChar) == "Instance" and targetPlayerOrChar:IsA("Model") then
		initialTargetChar = targetPlayerOrChar
		targetPlayer = Players:GetPlayerFromCharacter(initialTargetChar)
	end

	local char = LocalPlayer.Character
	local root = getRootPart(char)
	local tChar = (targetPlayer and targetPlayer.Character) or initialTargetChar
	local tRoot = getRootPart(tChar)
	if not root or not tRoot then return end

	local hum = getHumanoid(char)
	local tHum = getHumanoid(tChar)
	if not hum or hum.Health <= 0 or not tHum or tHum.Health <= 0 then return end

	isFlinging = true
	flingStartedAt = tick()
	stopFlyPhysics()

	local oldCF = root.CFrame
	local oldWalkSpeed = hum.WalkSpeed
	local oldJumpPower = hum.JumpPower
	local oldCameraType = Camera and Camera.CameraType or Enum.CameraType.Custom
	local oldCameraSubject = Camera and Camera.CameraSubject or hum
	local oldCameraCFrame = Camera and Camera.CFrame or CFrame.new()

	if Camera then
		pcall(function()
			Camera.CameraType = Enum.CameraType.Scriptable
			Camera.CFrame = oldCameraCFrame
		end)
	end

	local savedPartProps = {}
	for _, child in ipairs(char:GetDescendants()) do
		if child:IsA("BasePart") then
			savedPartProps[child] = {
				CanCollide = child.CanCollide,
				Massless = child.Massless,
				CustomPhysicalProperties = child.CustomPhysicalProperties
			}
		end
	end

	local restored = false
	local function restoreState()
		if restored then return end
		restored = true
		local curChar = LocalPlayer.Character
		local curRoot = getRootPart(curChar)
		local curHum = getHumanoid(curChar)
		cleanupFlingMovers(curRoot)

		for part, props in pairs(savedPartProps) do
			if part and part.Parent then
				pcall(function()
					part.CanCollide = props.CanCollide
					part.Massless = props.Massless
					part.CustomPhysicalProperties = props.CustomPhysicalProperties
				end)
			end
		end

		if curRoot and curRoot.Parent then
			pcall(function()
				curRoot.AssemblyLinearVelocity = Vector3.zero
				curRoot.AssemblyAngularVelocity = Vector3.zero
				curRoot.CFrame = oldCF
			end)
		end

		if curHum and curHum.Parent and curHum.Health > 0 then
			pcall(function()
				curHum.WalkSpeed = oldWalkSpeed
				curHum.JumpPower = oldJumpPower
				curHum:ChangeState(Enum.HumanoidStateType.GettingUp)
			end)
		end

		if Camera then
			pcall(function()
				Camera.CameraType = oldCameraType
				Camera.CameraSubject = (curHum and curHum.Parent and curHum) or oldCameraSubject
			end)
		end

		isFlinging = false
		flingStartedAt = 0
	end

	local ranOk, runErr = pcall(function()
		local power = math.clamp(tonumber(Config.FlingPower) or 185, 35, 300)
		local spinSpeed = math.max(power * 3400, 420000)
		local launchSpeed = math.max(power * 1550, 220000)

		refreshFlingOwnership()
		cleanupFlingMovers(root)

		pcall(function()
			hum:ChangeState(Enum.HumanoidStateType.Physics)
		end)

		for _, child in ipairs(char:GetDescendants()) do
			if child:IsA("BasePart") then
				pcall(function()
					local isCore = (child == root or child.Name == "Torso" or child.Name == "UpperTorso" or child.Name == "LowerTorso")
					child.CanCollide = isCore
					child.Massless = false
					if isCore then
						child.CustomPhysicalProperties = PhysicalProperties.new(100, 0.5, 1.0, 1.0, 1.0)
					end
				end)
			end
		end

		local bAV = Instance.new("BodyAngularVelocity")
		bAV.Name = "FlingTorque"
		bAV.AngularVelocity = Vector3.new(spinSpeed, spinSpeed * 3.3, spinSpeed)
		bAV.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
		bAV.P = 1e9
		bAV.Parent = root

		local bV = Instance.new("BodyVelocity")
		bV.Name = "FlingVelocity"
		bV.Velocity = Vector3.new(launchSpeed, launchSpeed * 1.4, launchSpeed)
		bV.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
		bV.P = 1e9
		bV.Parent = root

		local function runContactPass(passDuration, leadSec)
			local startTime = tick()
			local tickCount = 0
			local launched = false
			local lastTargetPos = tRoot.Position
			local anchorTargetPos = tRoot.Position

			while (tick() - startTime) < passDuration and scriptActive do
				tickCount = tickCount + 1
				char = LocalPlayer.Character
				root = getRootPart(char)
				hum = getHumanoid(char)
				tChar = (targetPlayer and targetPlayer.Character) or initialTargetChar
				tRoot = getRootPart(tChar)
				tHum = getHumanoid(tChar)

				if not tChar or not tChar.Parent or not tRoot or not tRoot.Parent or not tHum or tHum.Health <= 0 then
					launched = true
					break
				end
				if not char or not char.Parent or not root or not root.Parent or not hum or hum.Health <= 0 then
					break
				end

				ensureTargetCollidable(tChar, tRoot)

				if bAV.Parent ~= root then bAV.Parent = root end
				if bV.Parent ~= root then bV.Parent = root end
				refreshFlingOwnership()

				local stepDt = math.max(RunService.Heartbeat:Wait(), 0.008)
				local tVel = tRoot.AssemblyLinearVelocity or Vector3.zero
				local frameVel = (tRoot.Position - lastTargetPos) / stepDt
				lastTargetPos = tRoot.Position
				local effectiveVel = (tVel.Magnitude > frameVel.Magnitude) and tVel or frameVel
				local leadPos = tRoot.Position + (effectiveVel * (leadSec or 0.12))

				local theta = tickCount * 3.15
				local orbitRadius = (tickCount % 2 == 0) and 0.04 or 0.14
				local contactPos = leadPos + Vector3.new(math.cos(theta) * orbitRadius, -0.04, math.sin(theta) * orbitRadius)

				local flingVec = Vector3.new(
					math.cos(theta) * launchSpeed,
					launchSpeed * 1.45,
					math.sin(theta) * launchSpeed
				)

				root.CFrame = CFrame.new(contactPos, leadPos + effectiveVel * 0.06) * CFrame.Angles(theta, theta * 2.5, theta * 1.3)
				bV.Velocity = flingVec
				bAV.AngularVelocity = Vector3.new(spinSpeed, spinSpeed * 3.3, spinSpeed)
				root.AssemblyLinearVelocity = flingVec
				root.AssemblyAngularVelocity = bAV.AngularVelocity

				touchTargetBodyParts(root, tChar, tRoot)

				if tRoot.AssemblyLinearVelocity.Magnitude > 32 or (tRoot.Position - anchorTargetPos).Magnitude > 14 then
					launched = true
				end
			end

			return launched
		end

		local passConfigs = {
			{dur = 0.65, lead = 0.09},
			{dur = 0.55, lead = 0.14},
			{dur = 0.45, lead = 0.19},
			{dur = 0.40, lead = 0.24}
		}

		for idx, cfg in ipairs(passConfigs) do
			if not scriptActive then break end
			if idx > 1 then
				task.wait(0.025)
			end
			local didLaunch = runContactPass(cfg.dur, cfg.lead)
			if didLaunch then
				break
			end
		end

		pcall(function() bAV:Destroy() end)
		pcall(function() bV:Destroy() end)
	end)

	restoreState()
	if not ranOk then
		warn("[Upgraded Fling V6] Recovered safely: " .. tostring(runErr))
	end
end

function Actions.FlingMurder()
	if isFlinging and (tick() - flingStartedAt) > 3.0 then
		isFlinging = false
	end
	if isFlinging then
		SendNotification("Fling Murder", "Fling already executing...", 1.2)
		return
	end
	local murderer = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Murderer" then
			murderer = p
			break
		end
	end
	if murderer and murderer.Character then
		SendNotification("Fling Murder", "Flinging Murderer (" .. murderer.Name .. ")...", 1.8)
		task.spawn(flingCharacter, murderer)
	else
		SendNotification("Fling Murder", "Murderer not found or dead.", 2)
	end
end

function Actions.FlingSheriff()
	if isFlinging and (tick() - flingStartedAt) > 3.0 then
		isFlinging = false
	end
	if isFlinging then
		SendNotification("Fling Sheriff", "Fling already executing...", 1.2)
		return
	end
	local sheriff = nil
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and isPlayerAlive(p) and getPlayerRole(p) == "Sheriff" then
			sheriff = p
			break
		end
	end
	if sheriff and sheriff.Character then
		SendNotification("Fling Sheriff", "Flinging Sheriff (" .. sheriff.Name .. ")...", 1.8)
		task.spawn(flingCharacter, sheriff)
	else
		SendNotification("Fling Sheriff", "Sheriff not found or dead.", 2)
	end
end

function Actions.FlingSelected()
	if isFlinging and (tick() - flingStartedAt) > 3.0 then
		isFlinging = false
	end
	if isFlinging then
		SendNotification("Fling Selected", "Fling already executing...", 1.2)
		return
	end
	if not selectedFlingPlayerName or selectedFlingPlayerName == "None" then
		SendNotification("Fling Selected", "Select a player from the Fling Player List first.", 2)
		return
	end
	local targetPlayer = Players:FindFirstChild(selectedFlingPlayerName)
	if targetPlayer and targetPlayer ~= LocalPlayer and targetPlayer.Character and isPlayerAlive(targetPlayer) then
		SendNotification("Fling Selected", "Flinging " .. targetPlayer.Name .. "...", 1.8)
		task.spawn(flingCharacter, targetPlayer)
	else
		SendNotification("Fling Selected", "Selected player not found or dead.", 2)
		RefreshFlingPlayerList()
	end
end

function Actions.ResetCharacter()
	local hum = getHumanoid(LocalPlayer.Character)
	if hum then hum.Health = 0 end
end

-- SERVER HOP & REJOIN ENGINE
local function fetchHttpText(url)
	local reqFunc = (syn and syn.request) or http_request or request or (http and http.request)
	if reqFunc then
		local ok, resp = pcall(function()
			return reqFunc({
				Url = url,
				Method = "GET",
				Headers = {
					["User-Agent"] = "Mozilla/5.0"
				}
			})
		end)
		if ok and type(resp) == "table" and type(resp.Body) == "string" and #resp.Body > 0 then
			return resp.Body
		end
	end

	local okGet, bodyGet = pcall(function()
		return game:HttpGet(url)
	end)
	if okGet and type(bodyGet) == "string" and #bodyGet > 0 then
		return bodyGet
	end

	return nil
end

local function fetchPublicServers(sortOrder)
	local placeId = tostring(game.PlaceId)
	local urls = {
		"https://games.roblox.com/v1/games/" .. placeId .. "/servers/Public?sortOrder=" .. sortOrder .. "&excludeFullGames=true&limit=100",
		"https://games.roblox.com/v1/games/" .. placeId .. "/servers/0?sortOrder=" .. sortOrder .. "&excludeFullGames=true&limit=100"
	}

	for _, url in ipairs(urls) do
		local raw = fetchHttpText(url)
		if raw then
			local ok, decoded = pcall(function()
				return HttpService:JSONDecode(raw)
			end)
			if ok and type(decoded) == "table" and type(decoded.data) == "table" then
				return decoded.data
			end
		end
	end

	return nil
end

local function executePlaceTeleport(targetJobId)
	local placeId = game.PlaceId
	if targetJobId and targetJobId ~= "" then
		local ok1 = pcall(function()
			TeleportService:TeleportToPlaceInstance(placeId, targetJobId, LocalPlayer)
		end)
		if ok1 then
			return true
		end
	end

	local ok2 = pcall(function()
		TeleportService:Teleport(placeId, LocalPlayer)
	end)
	if ok2 then
		return true
	end

	local ok3 = pcall(function()
		local opts = Instance.new("TeleportOptions")
		if targetJobId and targetJobId ~= "" then
			opts.ServerInstanceId = targetJobId
		end
		TeleportService:TeleportAsync(placeId, {LocalPlayer}, opts)
	end)
	return ok3
end

local function queueReinject()
	local qot = (syn and syn.queue_on_teleport) or queue_on_teleport or queueonteleport or (fluxus and fluxus.queue_on_teleport)
	if qot then
		local code = [[
			task.spawn(function()
				repeat task.wait(0.5) until game:IsLoaded() and game:GetService("Players").LocalPlayer
				task.wait(1)
				if isfile and isfile("KerrHub.lua") then
					loadstring(readfile("KerrHub.lua"))()
				elseif isfile and isfile("scripts/kerr_hub.luau") then
					loadstring(readfile("scripts/kerr_hub.luau"))()
				elseif isfile and isfile("KerrHub/main.lua") then
					loadstring(readfile("KerrHub/main.lua"))()
				end
			end)
		]]
		pcall(qot, code)
	end
end

function Actions.RejoinServer()
	if isTeleportingServer then
		SendNotification("Rejoin", "Teleport already in progress...", 2)
		return
	end
	isTeleportingServer = true
	queueReinject()
	SendNotification("Rejoin Server", "Rejoining current server...", 2.5)

	task.spawn(function()
		local ok = executePlaceTeleport(game.JobId)
		if not ok then
			task.wait(0.4)
			ok = executePlaceTeleport(nil)
		end
		task.delay(4, function()
			isTeleportingServer = false
		end)
		if not ok then
			SendNotification("Rejoin Server", "Teleport request blocked by game/executor.", 3)
		end
	end)
end

function Actions.ServerHopRandom()
	if isTeleportingServer then
		SendNotification("Server Hop", "Teleport already in progress...", 2)
		return
	end
	isTeleportingServer = true
	queueReinject()
	SendNotification("Server Hop", "Finding another server...", 2.5)

	task.spawn(function()
		local servers = fetchPublicServers("Desc") or fetchPublicServers("Asc")
		if servers then
			local validServers = {}
			for _, s in ipairs(servers) do
				if type(s) == "table" and type(s.id) == "string" and s.id ~= game.JobId then
					local playing = tonumber(s.playing) or 0
					local maxPlayers = tonumber(s.maxPlayers) or 0
					if maxPlayers > 0 and playing >= 1 and playing < maxPlayers then
						table.insert(validServers, s)
					end
				end
			end

			if #validServers > 0 then
				local chosen = validServers[math.random(1, #validServers)]
				SendNotification("Server Hop", "Joining server (" .. tostring(chosen.playing) .. "/" .. tostring(chosen.maxPlayers) .. ")...", 3)
				local ok = executePlaceTeleport(chosen.id)
				if not ok then
					executePlaceTeleport(nil)
				end
				task.delay(4, function()
					isTeleportingServer = false
				end)
				return
			end
		end

		SendNotification("Server Hop", "Using direct place teleport fallback...", 2.5)
		executePlaceTeleport(nil)
		task.delay(4, function()
			isTeleportingServer = false
		end)
	end)
end

function Actions.ServerHopLowPop()
	if isTeleportingServer then
		SendNotification("Server Hop", "Teleport already in progress...", 2)
		return
	end
	isTeleportingServer = true
	queueReinject()
	SendNotification("Server Hop", "Finding low-population server...", 2.5)

	task.spawn(function()
		local servers = fetchPublicServers("Asc")
		if servers then
			local candidates = {}
			for _, s in ipairs(servers) do
				if type(s) == "table" and type(s.id) == "string" and s.id ~= game.JobId then
					local playing = tonumber(s.playing) or 0
					local maxPlayers = tonumber(s.maxPlayers) or 0
					if maxPlayers > 0 and playing >= 1 and playing < maxPlayers then
						table.insert(candidates, s)
					end
				end
			end

			table.sort(candidates, function(a, b)
				return (tonumber(a.playing) or 999) < (tonumber(b.playing) or 999)
			end)

			if #candidates > 0 then
				local chosen = candidates[1]
				SendNotification("Server Hop", "Joining low-pop (" .. tostring(chosen.playing) .. "/" .. tostring(chosen.maxPlayers) .. ")...", 3)
				local ok = executePlaceTeleport(chosen.id)
				if not ok then
					executePlaceTeleport(nil)
				end
				task.delay(4, function()
					isTeleportingServer = false
				end)
				return
			end
		end

		SendNotification("Server Hop", "No server list available; trying fallback...", 2.5)
		executePlaceTeleport(nil)
		task.delay(4, function()
			isTeleportingServer = false
		end)
	end)
end

function Actions.Unload()
	if getgenv().KerrHubUnload then
		getgenv().KerrHubUnload()
	end
end

local function Main()
	local UIS = UserInputService

	local function getParent()
		local ok, hui = pcall(function()
			return gethui and gethui()
		end)
		if ok and hui then return hui end
		return game:GetService("CoreGui")
	end

	local parent = getParent()
	pcall(function()
		local old = parent:FindFirstChild("KerrHubScripts")
		if old then old:Destroy() end
	end)
	pcall(function()
		local oldNotify = parent:FindFirstChild("KerrHubGlassNotify")
		if oldNotify then oldNotify:Destroy() end
	end)

	local function make(class, props, par)
		local obj = Instance.new(class)
		for k, v in pairs(props or {}) do
			obj[k] = v
		end
		if par then obj.Parent = par end
		return obj
	end

	local function corner(obj, radius)
		make("UICorner", {CornerRadius = UDim.new(0, radius)}, obj)
	end

	local function outline(obj)
		make("UIStroke", {Color = C.stroke, Thickness = 1}, obj)
	end

	local function tween(obj, duration, props)
		TweenService:Create(
			obj,
			TweenInfo.new(duration, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
			props
		):Play()
	end

	-- MODERN SOUND ENGINE (CLICK + TOGGLE + ACTION FEEDBACK)
	local soundFolder = make("Folder", {
		Name = "KerrHubSoftSounds"
	}, SoundService)

	local clickSoundPool = {}
	local clickSoundIdx = 1

	for i = 1, 5 do
		local s = Instance.new("Sound")
		s.Name = "ModernClick_" .. tostring(i)
		s.SoundId = "rbxassetid://6895079853"
		s.Volume = 0.22
		s.PlaybackSpeed = 1.32
		s.RollOffMode = Enum.RollOffMode.Linear
		s.Parent = soundFolder
		table.insert(clickSoundPool, s)
	end

	local function playEngineSound(pitchBoost, vol)
		local s = clickSoundPool[clickSoundIdx]
		clickSoundIdx = (clickSoundIdx % #clickSoundPool) + 1
		if s and s.Parent then
			pcall(function()
				s.Volume = vol or 0.22
				s.PlaybackSpeed = pitchBoost or 1.32
				s.TimePosition = 0
				s:Play()
			end)
		end
	end
	_G.KerrHubPlaySound = playEngineSound

	-- BLACK THEME GLASS NOTIFICATION SYSTEM
	local notifyGui = make("ScreenGui", {
		Name = "KerrHubGlassNotify",
		ResetOnSpawn = false,
		DisplayOrder = 1005,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	}, parent)

	local notifyStack = make("Frame", {
		Name = "ToastStack",
		Size = UDim2.new(0, 310, 1, -28),
		Position = UDim2.new(1, -18, 0, 14),
		AnchorPoint = Vector2.new(1, 0),
		BackgroundTransparency = 1,
		ZIndex = 100
	}, notifyGui)

	make("UIListLayout", {
		Padding = UDim.new(0, 8),
		FillDirection = Enum.FillDirection.Vertical,
		HorizontalAlignment = Enum.HorizontalAlignment.Right,
		VerticalAlignment = Enum.VerticalAlignment.Bottom,
		SortOrder = Enum.SortOrder.LayoutOrder
	}, notifyStack)

	local activeToasts = {}
	local toastCounter = 0
	local blackGlassBg = Color3.fromRGB(7, 7, 10)
	local blackBadgeBg = Color3.fromRGB(16, 16, 22)

	local function pushGlassNotification(title, message, duration)
		if not notifyStack or not notifyStack.Parent then return end
		toastCounter = toastCounter + 1
		local life = math.clamp(tonumber(duration) or 3.2, 1.2, 10)
		local titleStr = tostring(title or "Kerr Hub")
		local msgStr = tostring(message or "")

		local lowerTitle = string.lower(titleStr)
		local lowerMsg = string.lower(msgStr)
		local accentCol = C.ACCENT
		local badgeText = "KH"
		if string.find(lowerTitle, "alert", 1, true) or string.find(lowerTitle, "murder", 1, true) or string.find(lowerTitle, "danger", 1, true) or string.find(lowerMsg, "not found", 1, true) or string.find(lowerMsg, "invalid", 1, true) or string.find(lowerMsg, "failed", 1, true) or string.find(lowerMsg, "blocked", 1, true) then
			accentCol = C.bad
			badgeText = "!"
		elseif string.find(lowerTitle, "sheriff", 1, true) or string.find(lowerTitle, "fling", 1, true) or string.find(lowerTitle, "gun", 1, true) or string.find(lowerMsg, "saved", 1, true) or string.find(lowerMsg, "copied", 1, true) or string.find(lowerMsg, "loaded", 1, true) then
			accentCol = C.good
			badgeText = "✓"
		end

		local card = make("Frame", {
			Name = "GlassToast_" .. tostring(toastCounter),
			Size = UDim2.fromOffset(304, 62),
			BackgroundColor3 = blackGlassBg,
			BackgroundTransparency = 0.22,
			BorderSizePixel = 0,
			ClipsDescendants = true,
			LayoutOrder = toastCounter,
			ZIndex = 102
		}, notifyStack)
		corner(card, 14)

		local cardStroke = make("UIStroke", {
			Color = Color3.fromRGB(38, 38, 48),
			Transparency = 0.25,
			Thickness = 1.15
		}, card)

		local glassGrad = make("UIGradient", {
			Color = ColorSequence.new({
				ColorSequenceKeypoint.new(0, Color3.fromRGB(28, 28, 36)),
				ColorSequenceKeypoint.new(1, Color3.fromRGB(4, 4, 6))
			}),
			Transparency = NumberSequence.new({
				NumberSequenceKeypoint.new(0, 0.72),
				NumberSequenceKeypoint.new(1, 0.92)
			}),
			Rotation = 135
		}, card)
		glassGrad.Enabled = true

		local leftStripe = make("Frame", {
			Size = UDim2.fromOffset(3, 34),
			Position = UDim2.fromOffset(10, 14),
			BackgroundColor3 = accentCol,
			BorderSizePixel = 0,
			ZIndex = 103
		}, card)
		corner(leftStripe, 2)

		local badge = make("Frame", {
			Size = UDim2.fromOffset(26, 26),
			Position = UDim2.fromOffset(20, 17),
			BackgroundColor3 = blackBadgeBg,
			BackgroundTransparency = 0.18,
			BorderSizePixel = 0,
			ZIndex = 103
		}, card)
		corner(badge, 8)
		make("UIStroke", {
			Color = accentCol,
			Transparency = 0.35,
			Thickness = 1
		}, badge)

		make("TextLabel", {
			Size = UDim2.fromScale(1, 1),
			BackgroundTransparency = 1,
			Text = badgeText,
			Font = Enum.Font.GothamBlack,
			TextSize = 11,
			TextColor3 = accentCol,
			ZIndex = 104
		}, badge)

		make("TextLabel", {
			Size = UDim2.new(1, -64, 0, 16),
			Position = UDim2.fromOffset(54, 11),
			BackgroundTransparency = 1,
			Text = string.upper(titleStr),
			Font = Enum.Font.GothamBold,
			TextSize = 10,
			TextColor3 = accentCol,
			TextXAlignment = Enum.TextXAlignment.Left,
			TextTruncate = Enum.TextTruncate.AtEnd,
			ZIndex = 103
		}, card)

		make("TextLabel", {
			Size = UDim2.new(1, -64, 0, 22),
			Position = UDim2.fromOffset(54, 26),
			BackgroundTransparency = 1,
			Text = msgStr,
			Font = Enum.Font.GothamMedium,
			TextSize = 11,
			TextColor3 = Color3.fromRGB(244, 244, 248),
			TextXAlignment = Enum.TextXAlignment.Left,
			TextWrapped = true,
			ZIndex = 103
		}, card)

		local progressBg = make("Frame", {
			Size = UDim2.new(1, 0, 0, 2),
			Position = UDim2.new(0, 0, 1, -2),
			BackgroundColor3 = Color3.fromRGB(24, 24, 32),
			BackgroundTransparency = 0.2,
			BorderSizePixel = 0,
			ZIndex = 104
		}, card)

		local progressFill = make("Frame", {
			Size = UDim2.fromScale(1, 1),
			BackgroundColor3 = accentCol,
			BorderSizePixel = 0,
			ZIndex = 105
		}, progressBg)

		table.insert(activeToasts, card)
		while #activeToasts > 4 do
			local oldest = table.remove(activeToasts, 1)
			if oldest and oldest.Parent then
				pcall(function() oldest:Destroy() end)
			end
		end

		card.Position = UDim2.fromOffset(40, 0)
		TweenService:Create(
			card,
			TweenInfo.new(0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.Out),
			{Position = UDim2.fromOffset(0, 0)}
		):Play()

		local barTween = TweenService:Create(
			progressFill,
			TweenInfo.new(life, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
			{Size = UDim2.fromScale(0, 1)}
		)
		barTween:Play()

		task.delay(life, function()
			if not card or not card.Parent then return end
			pcall(function() barTween:Cancel() end)
			local outTween = TweenService:Create(
				card,
				TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
				{
					BackgroundTransparency = 1,
					Size = UDim2.fromOffset(304, 0)
				}
			)
			pcall(function() cardStroke.Transparency = 1 end)
			for _, desc in ipairs(card:GetDescendants()) do
				pcall(function()
					if desc:IsA("TextLabel") then
						desc.TextTransparency = 1
					elseif desc:IsA("Frame") then
						desc.BackgroundTransparency = 1
					elseif desc:IsA("UIStroke") then
						desc.Transparency = 1
					end
				end)
			end
			outTween:Play()
			outTween.Completed:Connect(function()
				for i, t in ipairs(activeToasts) do
					if t == card then
						table.remove(activeToasts, i)
						break
					end
				end
				if card and card.Parent then
					pcall(function() card:Destroy() end)
				end
			end)
		end)
	end

	local function notify(msg)
		pushGlassNotification("Kerr Hub V 2.0", tostring(msg or ""), 3.2)
	end

	notify("Loading Kerr Hub V 2.0 Glass UI...")

	local gui = make("ScreenGui", {
		Name = "KerrHubScripts",
		ResetOnSpawn = false,
		DisplayOrder = 999,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	}, parent)

	-- ROUND TIMER & ALIVE COUNTER CORNER HUD
	local hudFrame = make("Frame", {
		Name = "RoundStatusHUD",
		Size = UDim2.fromOffset(236, 52),
		Position = UDim2.new(0.5, 0, 0, 14),
		AnchorPoint = Vector2.new(0.5, 0),
		BackgroundColor3 = C.bg,
		BackgroundTransparency = 0.22,
		BorderSizePixel = 0,
		Visible = Config.RoundHUD,
		ZIndex = 45
	}, gui)
	corner(hudFrame, 10)
	local hudStroke = make("UIStroke", {Color = C.stroke, Transparency = 0.3, Thickness = 1.1}, hudFrame)

	local hudTopLabel = make("TextLabel", {
		Size = UDim2.new(1, -16, 0, 18),
		Position = UDim2.fromOffset(8, 6),
		BackgroundTransparency = 1,
		Text = "ROUND: LOBBY",
		Font = Enum.Font.GothamBlack,
		TextSize = 11,
		TextColor3 = C.ACCENT,
		TextXAlignment = Enum.TextXAlignment.Center,
		ZIndex = 46
	}, hudFrame)

	local hudSubLabel = make("TextLabel", {
		Size = UDim2.new(1, -16, 0, 16),
		Position = UDim2.fromOffset(8, 27),
		BackgroundTransparency = 1,
		Text = "Innocents: 0 | Sheriff: Alive",
		Font = Enum.Font.GothamBold,
		TextSize = 10,
		TextColor3 = C.text,
		TextXAlignment = Enum.TextXAlignment.Center,
		ZIndex = 46
	}, hudFrame)

	local WIN_W, WIN_H = 820, 560
	local window = make("Frame", {
		Name = "Window",
		Size = UDim2.fromOffset(WIN_W, WIN_H),
		Position = UDim2.new(0.5, -90, 0.5, 45),
		AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundColor3 = C.bg,
		BackgroundTransparency = 0.14,
		BorderSizePixel = 0,
		ClipsDescendants = true
	}, gui)
	corner(window, 12)
	outline(window)

	-- CUSTOM BACKGROUND IMAGE LAYER
	local bgImage = make("ImageLabel", {
		Name = "CustomBackground",
		Size = UDim2.fromScale(1, 1),
		Position = UDim2.fromScale(0, 0),
		BackgroundTransparency = 1,
		Image = "",
		ImageTransparency = 0.35,
		ScaleType = Enum.ScaleType.Crop,
		ZIndex = 0,
		Visible = false
	}, window)
	corner(bgImage, 12)

	local scale = make("UIScale", {Scale = 1}, window)
	local baseScale = 1
	pcall(function()
		local size = workspace.CurrentCamera.ViewportSize
		baseScale = math.clamp(math.min((size.X - 280) / WIN_W, (size.Y - 40) / WIN_H), 0.5, 1)
	end)
	scale.Scale = baseScale

	local header = make("Frame", {
		Size = UDim2.new(1, 0, 0, 68),
		BackgroundTransparency = 1,
		ZIndex = 2
	}, window)
	make("Frame", {
		Size = UDim2.new(0, 1, 1, 0),
		Position = UDim2.fromOffset(100, 0),
		BackgroundColor3 = C.stroke,
		BackgroundTransparency = 0.25,
		BorderSizePixel = 0,
		ZIndex = 2
	}, window)

	local searchFrame = make("Frame", {
		Name = "SearchContainer",
		Size = UDim2.fromOffset(170, 30),
		Position = UDim2.new(1, -258, 0, 19),
		BackgroundColor3 = C.chip,
		BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
		BorderSizePixel = 0
	}, header)
	corner(searchFrame, 8)
	outline(searchFrame)

	local searchLens = make("Frame", {
		Size = UDim2.fromOffset(9, 9),
		Position = UDim2.fromOffset(10, 8),
		BackgroundTransparency = 1,
		BorderSizePixel = 0
	}, searchFrame)
	corner(searchLens, 8)
	make("UIStroke", {Color = C.sub, Thickness = 1.7}, searchLens)
	make("Frame", {
		Size = UDim2.fromOffset(6, 2),
		Position = UDim2.fromOffset(17, 18),
		Rotation = 45,
		BackgroundColor3 = C.sub,
		BorderSizePixel = 0
	}, searchFrame)

	local searchBox = make("TextBox", {
		Name = "Search",
		Size = UDim2.new(1, -34, 1, 0),
		Position = UDim2.fromOffset(29, 0),
		BackgroundTransparency = 1,
		Text = "",
		PlaceholderText = "Search features",
		PlaceholderColor3 = C.sub,
		TextColor3 = C.text,
		Font = Enum.Font.Gotham,
		TextSize = 10,
		TextXAlignment = Enum.TextXAlignment.Left,
		ClearTextOnFocus = false,
		BorderSizePixel = 0
	}, searchFrame)

	local logo = make("Frame", {
		Name = "Logo",
		Size = UDim2.fromOffset(44, 44),
		Position = UDim2.fromOffset(28, 12),
		BackgroundColor3 = C.ACCENT,
		BackgroundTransparency = 0.08,
		BorderSizePixel = 0,
		ClipsDescendants = true
	}, header)
	corner(logo, 12)
	local logoGradient = make("UIGradient", {
		Color = ColorSequence.new(C.ACCENT, Color3.fromRGB(157, 116, 190)),
		Rotation = 45
	}, logo)

	local logoLetterShadow = make("TextLabel", {
		Name = "LogoLetterShadow",
		Size = UDim2.fromScale(1, 1),
		Position = UDim2.fromOffset(1, 2),
		BackgroundTransparency = 1,
		Text = "K",
		Font = Enum.Font.GothamBlack,
		TextSize = 28,
		TextColor3 = Color3.fromRGB(89, 52, 112),
		TextXAlignment = Enum.TextXAlignment.Center,
		TextYAlignment = Enum.TextYAlignment.Center,
		Rotation = -8
	}, logo)

	local logoLetter = make("TextLabel", {
		Name = "LogoLetter",
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		Text = "K",
		Font = Enum.Font.GothamBlack,
		TextSize = 28,
		TextColor3 = Color3.fromRGB(255, 250, 255),
		TextStrokeColor3 = Color3.fromRGB(142, 92, 170),
		TextStrokeTransparency = 0.55,
		TextXAlignment = Enum.TextXAlignment.Center,
		TextYAlignment = Enum.TextYAlignment.Center,
		Rotation = -8
	}, logo)

	local logoImage = make("ImageLabel", {
		Name = "CustomLogo",
		Size = UDim2.fromScale(1, 1),
		Position = UDim2.fromScale(0, 0),
		BackgroundTransparency = 1,
		Image = "",
		ScaleType = Enum.ScaleType.Crop,
		ZIndex = 3,
		Visible = false
	}, logo)
	corner(logoImage, 12)

	-- CLEAR, SHARP "Kerr hub" PANEL TITLE
	local panelTitleOuterGlow = make("TextLabel", {
		Name = "PanelTitleOuterGlow",
		Size = UDim2.fromOffset(290, 30),
		Position = UDim2.fromOffset(118, 9),
		BackgroundTransparency = 1,
		Text = "Kerr hub",
		Font = Enum.Font.FredokaOne,
		TextSize = 24,
		TextColor3 = C.ACCENT,
		TextTransparency = 0.78,
		TextStrokeColor3 = Color3.fromRGB(22, 16, 28),
		TextStrokeTransparency = 0.45,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 2
	}, header)

	local panelTitleMidGlow = make("TextLabel", {
		Name = "PanelTitleMidGlow",
		Size = UDim2.fromOffset(290, 30),
		Position = UDim2.fromOffset(118, 9),
		BackgroundTransparency = 1,
		Text = "Kerr hub",
		Font = Enum.Font.FredokaOne,
		TextSize = 24,
		TextColor3 = C.text,
		TextTransparency = 0.45,
		TextStrokeColor3 = Color3.fromRGB(18, 14, 22),
		TextStrokeTransparency = 0.35,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 3
	}, header)

	local panelTitleLabel = make("TextLabel", {
		Name = "PanelTitleLabel",
		Size = UDim2.fromOffset(290, 30),
		Position = UDim2.fromOffset(118, 9),
		BackgroundTransparency = 1,
		Text = "Kerr hub",
		Font = Enum.Font.FredokaOne,
		TextSize = 24,
		TextColor3 = Color3.fromRGB(246, 244, 250),
		TextStrokeColor3 = Color3.fromRGB(18, 14, 22),
		TextStrokeTransparency = 0.25,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 4
	}, header)

	local titleGlowGrad = make("UIGradient", {
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, C.text),
			ColorSequenceKeypoint.new(0.5, C.ACCENT),
			ColorSequenceKeypoint.new(1, C.text)
		}),
		Offset = Vector2.new(-0.6, 0)
	}, panelTitleLabel)

	local titleGlowTween = TweenService:Create(
		titleGlowGrad,
		TweenInfo.new(2.4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
		{Offset = Vector2.new(0.6, 0)}
	)
	titleGlowTween:Play()

	local titlePulseTween = TweenService:Create(
		panelTitleOuterGlow,
		TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
		{TextTransparency = 0.65}
	)
	titlePulseTween:Play()

	local titleMidPulseTween = TweenService:Create(
		panelTitleMidGlow,
		TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
		{TextTransparency = 0.35}
	)
	titleMidPulseTween:Play()

	local gameTitleLabel = make("TextLabel", {
		Name = "ExperienceName",
		Size = UDim2.fromOffset(270, 14),
		Position = UDim2.fromOffset(120, 41),
		BackgroundTransparency = 1,
		Text = "V 2.0 · by biyxznd · " .. DISCORD_INVITE,
		Font = Enum.Font.Gotham,
		TextSize = 10,
		TextColor3 = C.sub,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd
	}, header)

	local function headerButton(txt, x)
		local b = make("TextButton", {
			Size = UDim2.fromOffset(30, 26),
			Position = UDim2.new(1, x, 0, 21),
			BackgroundColor3 = C.row,
			BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
			Text = txt,
			TextColor3 = C.text,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			BorderSizePixel = 0,
			AutoButtonColor = false
		}, header)
		corner(b, 7)
		outline(b)
		return b
	end

	local closeBtn = headerButton("X", -46)
	local minBtn = headerButton("-", -82)

	local dragging, dragStart, startPos
	header.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = window.Position
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			window.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)

	local sidebar = make("Frame", {
		Size = UDim2.new(0, 100, 1, 0),
		Position = UDim2.fromOffset(0, 0),
		BackgroundTransparency = 1,
		ZIndex = 2
	}, window)

	local tabList = make("ScrollingFrame", {
		Size = UDim2.new(1, -12, 1, -88),
		Position = UDim2.fromOffset(6, 80),
		BackgroundTransparency = 1,
		ScrollBarThickness = 2,
		ScrollBarImageColor3 = C.off,
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		CanvasSize = UDim2.new()
	}, sidebar)

	make("UIListLayout", {
		Padding = UDim.new(0, 5),
		SortOrder = Enum.SortOrder.LayoutOrder
	}, tabList)

	task.spawn(function()
		local ok, info = pcall(function()
			return MarketplaceService:GetProductInfo(game.PlaceId)
		end)
		if ok and info and info.Name and gameTitleLabel and gameTitleLabel.Parent then
			gameTitleLabel.Text = "V 2.0 · by biyxznd · " .. info.Name
		end
	end)

	local content = make("Frame", {
		Size = UDim2.new(1, -126, 1, -116),
		Position = UDim2.fromOffset(114, 74),
		BackgroundTransparency = 1,
		ZIndex = 2
	}, window)

	local status = make("TextLabel", {
		Size = UDim2.new(1, -126, 0, 24),
		Position = UDim2.new(0, 114, 1, -36),
		BackgroundTransparency = 1,
		Text = "READY",
		Font = Enum.Font.GothamBold,
		TextSize = 11,
		TextColor3 = C.good,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 2
	}, window)

	local function setStatus(txt, col)
		status.Text = "● " .. txt
		status.TextColor3 = col or C.good
	end

	SendNotification = function(title, text, duration)
		setStatus((title and (title .. ": ") or "") .. tostring(text or ""), C.ACCENT)
		pushGlassNotification(title or "Kerr Hub V 2.0", tostring(text or ""), duration or 3.2)
	end

	local pages, tabs = {}, {}
	local tabIcons = {
		Combat = "C",
		AutoFarm = "F",
		Visuals = "V",
		Teleports = "T",
		Trolling = "K",
		Emotes = "E",
		Misc = "M",
		Settings = "S"
	}

	local activePage = "Combat"
	local searchableRows = {}

	local function applySearchFilter()
		local q = searchBox.Text:lower():match("^%s*(.-)%s*$")
		if q == "" then
			for _, entry in ipairs(searchableRows) do
				entry.row.Visible = true
			end
			for n, p in pairs(pages) do
				p.Visible = (n == activePage)
			end
			return
		end

		local pageMatches = {}
		for _, entry in ipairs(searchableRows) do
			local matched = entry.text:find(q, 1, true) ~= nil
			entry.row.Visible = matched
			if matched and entry.pageName then
				pageMatches[entry.pageName] = true
			end
		end

		for n, p in pairs(pages) do
			p.Visible = (pageMatches[n] == true)
		end
	end

	local function registerSearchable(row, pageName, extraTexts)
		local parts = {}
		for _, desc in ipairs(row:GetDescendants()) do
			if desc:IsA("TextLabel") or desc:IsA("TextButton") then
				if desc.Text and desc.Text ~= "" then
					table.insert(parts, desc.Text)
				end
			end
		end
		for _, t in ipairs(extraTexts or {}) do
			if t and t ~= "" then
				table.insert(parts, t)
			end
		end
		table.insert(searchableRows, {
			row = row,
			pageName = pageName,
			text = table.concat(parts, " "):lower()
		})
	end

	local function showPage(name)
		if not pages[name] then
			name = "Combat"
		end
		activePage = name
		playEngineSound(1.22, 0.16)

		for n, t in pairs(tabs) do
			local active = n == name
			t.btn.BackgroundColor3 = active and C.row or C.side
			t.btn.BackgroundTransparency = active and 0.2 or 0.35
			t.btn.TextColor3 = active and C.text or C.sub
			t.bar.Visible = active
		end

		local q = searchBox.Text:lower():match("^%s*(.-)%s*$")
		if q ~= "" then
			applySearchFilter()
			return
		end

		for n, p in pairs(pages) do
			p.Visible = (n == name)
		end
	end

	local function newTab(name, order)
		local b = make("TextButton", {
			Size = UDim2.new(1, -8, 0, 44),
			BackgroundColor3 = C.side,
			BackgroundTransparency = 0.35,
			Text = (tabIcons[name] or "•") .. "\n" .. name,
			Font = Enum.Font.GothamBold,
			TextSize = 10,
			TextColor3 = C.sub,
			TextXAlignment = Enum.TextXAlignment.Center,
			AutoButtonColor = false,
			LayoutOrder = order,
			BorderSizePixel = 0
		}, tabList)
		corner(b, 9)

		local bar = make("Frame", {
			Size = UDim2.fromOffset(3, 18),
			Position = UDim2.new(0, 2, 0.5, -9),
			BackgroundColor3 = C.ACCENT,
			BorderSizePixel = 0,
			Visible = false
		}, b)
		corner(bar, 2)

		tabs[name] = {btn = b, bar = bar}
		pages[name] = make("Frame", {
			Size = UDim2.fromScale(1, 1),
			BackgroundTransparency = 1,
			Visible = false
		}, content)
		pages[name]:SetAttribute("TabName", name)

		b.MouseButton1Click:Connect(function()
			showPage(name)
		end)

		return pages[name]
	end

	local function getPageName(container)
		local cur = container
		while cur and cur ~= gui do
			local tabName = cur:GetAttribute("TabName")
			if tabName then return tabName end
			cur = cur.Parent
		end
		return nil
	end

	local function column(page, x, w, title)
		make("TextLabel", {
			Size = UDim2.new(w, -8, 0, 18),
			Position = UDim2.new(x, 0, 0, 0),
			BackgroundTransparency = 1,
			Text = title,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Left
		}, page)

		local col = make("ScrollingFrame", {
			Size = UDim2.new(w, -8, 1, -26),
			Position = UDim2.new(x, 0, 0, 26),
			BackgroundColor3 = C.side,
			BackgroundTransparency = 0.34,
			BorderSizePixel = 0,
			ScrollBarThickness = 3,
			ScrollBarImageColor3 = C.off,
			AutomaticCanvasSize = Enum.AutomaticSize.Y,
			CanvasSize = UDim2.new()
		}, page)

		corner(col, 9)
		outline(col)

		make("UIPadding", {
			PaddingTop = UDim.new(0, 8),
			PaddingLeft = UDim.new(0, 8),
			PaddingRight = UDim.new(0, 8),
			PaddingBottom = UDim.new(0, 8)
		}, col)

		make("UIListLayout", {
			Padding = UDim.new(0, 8),
			SortOrder = Enum.SortOrder.LayoutOrder
		}, col)

		return col
	end

	local binds, allToggles = {}, {}

	-- MODERN AESTHETIC PILL TOGGLE ROW (NO DESCRIPTIONS + CLICK SOUND)
	local function toggleRow(col, order, title, _unusedDesc, key, onChange, defaultState)
		local row = make("Frame", {
			Size = UDim2.new(1, 0, 0, 40),
			BackgroundColor3 = C.row,
			BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
			BorderSizePixel = 0,
			LayoutOrder = order
		}, col)
		corner(row, 10)

		local rowStroke = make("UIStroke", {
			Color = C.stroke,
			Transparency = 0.45,
			Thickness = 1
		}, row)

		make("TextLabel", {
			Size = UDim2.new(1, -138, 1, 0),
			Position = UDim2.fromOffset(14, 0),
			BackgroundTransparency = 1,
			Text = title,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Left,
			TextTruncate = Enum.TextTruncate.AtEnd
		}, row)

		local switchBtn = make("TextButton", {
			Name = "ModernPillToggle",
			Size = UDim2.fromOffset(56, 24),
			Position = UDim2.new(1, -66, 0.5, -12),
			BackgroundColor3 = C.chip,
			BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
			Text = "",
			BorderSizePixel = 0,
			AutoButtonColor = false
		}, row)
		corner(switchBtn, 12)

		local switchStroke = make("UIStroke", {
			Color = C.off,
			Thickness = 1.4
		}, switchBtn)

		local stateTag = make("TextLabel", {
			Name = "StateLabel",
			Size = UDim2.new(1, -24, 1, 0),
			Position = UDim2.fromOffset(21, 0),
			BackgroundTransparency = 1,
			Text = "OFF",
			Font = Enum.Font.GothamBlack,
			TextSize = 8,
			TextColor3 = C.sub,
			TextXAlignment = Enum.TextXAlignment.Center
		}, switchBtn)

		local thumb = make("Frame", {
			Name = "Thumb",
			Size = UDim2.fromOffset(16, 16),
			Position = UDim2.fromOffset(4, 4),
			BackgroundColor3 = C.sub,
			BorderSizePixel = 0
		}, switchBtn)
		corner(thumb, 8)

		if key then
			local chip = make("TextLabel", {
				Size = UDim2.fromOffset(28, 20),
				Position = UDim2.new(1, -100, 0.5, -10),
				BackgroundColor3 = C.chip,
				BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
				Text = key.Name,
				Font = Enum.Font.GothamBold,
				TextSize = 10,
				TextColor3 = C.sub,
				BorderSizePixel = 0
			}, row)
			corner(chip, 5)
		end

		local obj = {
			state = false,
			Row = row,
			Switch = switchBtn,
			Stroke = switchStroke
		}

		function obj.Set(v, silent)
			local active = v and true or false
			obj.state = active

			if active then
				tween(row, 0.16, {BackgroundColor3 = C.rowHover, BackgroundTransparency = 0.2})
				tween(rowStroke, 0.16, {Color = C.ACCENT, Transparency = 0.2})
				tween(switchBtn, 0.16, {BackgroundColor3 = C.ACCENT, BackgroundTransparency = 0.08})
				tween(switchStroke, 0.16, {Color = C.text})
				tween(thumb, 0.16, {
					Position = UDim2.fromOffset(36, 4),
					BackgroundColor3 = C.bg
				})
				stateTag.Position = UDim2.fromOffset(4, 0)
				stateTag.Size = UDim2.new(1, -24, 1, 0)
				stateTag.Text = "ON"
				stateTag.TextColor3 = C.bg
			else
				tween(row, 0.16, {BackgroundColor3 = C.row, BackgroundTransparency = FEATURE_ROW_TRANSPARENCY})
				tween(rowStroke, 0.16, {Color = C.stroke, Transparency = 0.45})
				tween(switchBtn, 0.16, {BackgroundColor3 = C.chip, BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY})
				tween(switchStroke, 0.16, {Color = C.off})
				tween(thumb, 0.16, {
					Position = UDim2.fromOffset(4, 4),
					BackgroundColor3 = C.sub
				})
				stateTag.Position = UDim2.fromOffset(21, 0)
				stateTag.Size = UDim2.new(1, -24, 1, 0)
				stateTag.Text = "OFF"
				stateTag.TextColor3 = C.sub
			end

			if not silent then
				playEngineSound(active and 1.48 or 1.05, 0.24)
				if onChange then
					onChange(active)
				end
			end
			if not isSyncingUI and AutoSaveConfig then
				AutoSaveConfig()
			end
		end

		function obj.RefreshTheme()
			if obj.state then
				rowStroke.Color = C.ACCENT
				switchBtn.BackgroundColor3 = C.ACCENT
				switchBtn.BackgroundTransparency = 0.08
				switchStroke.Color = C.text
				thumb.BackgroundColor3 = C.bg
				stateTag.TextColor3 = C.bg
			else
				rowStroke.Color = C.stroke
				switchBtn.BackgroundColor3 = C.chip
				switchBtn.BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY
				switchStroke.Color = C.off
				thumb.BackgroundColor3 = C.sub
				stateTag.TextColor3 = C.sub
			end
		end

		obj.SetState = function(v, silent) obj.Set(v, silent) end
		obj.GetState = function() return obj.state end

		function obj.Toggle()
			obj.Set(not obj.state, false)
		end

		switchBtn.MouseEnter:Connect(function()
			if not obj.state then
				tween(row, 0.12, {BackgroundColor3 = C.rowHover, BackgroundTransparency = 0.22})
				tween(switchStroke, 0.12, {Color = C.ACCENT})
			end
		end)

		switchBtn.MouseLeave:Connect(function()
			if not obj.state then
				tween(row, 0.12, {BackgroundColor3 = C.row, BackgroundTransparency = FEATURE_ROW_TRANSPARENCY})
				tween(switchStroke, 0.12, {Color = C.off})
			end
		end)

		switchBtn.MouseButton1Click:Connect(obj.Toggle)
		if key then binds[key] = obj end
		table.insert(allToggles, obj)
		registerSearchable(row, getPageName(col), {title})

		obj.Set(defaultState and true or false, true)
		return obj
	end

	local function sliderRow(col, order, title, min, max, default, suffix, callback, isFloat)
		local row = make("Frame", {
			Size = UDim2.new(1, 0, 0, 52),
			BackgroundColor3 = C.row,
			BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
			BorderSizePixel = 0,
			LayoutOrder = order
		}, col)
		corner(row, 9)
		make("UIStroke", {Color = C.stroke, Transparency = 0.45, Thickness = 1}, row)

		make("TextLabel", {
			Size = UDim2.new(0.6, 0, 0, 16),
			Position = UDim2.fromOffset(14, 8),
			BackgroundTransparency = 1,
			Text = title,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Left
		}, row)

		local valueLabel = make("TextLabel", {
			Size = UDim2.new(0.4, -14, 0, 16),
			Position = UDim2.new(0.6, 0, 0, 8),
			BackgroundTransparency = 1,
			Text = "",
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Right
		}, row)

		local track = make("Frame", {
			Size = UDim2.new(1, -28, 0, 4),
			Position = UDim2.fromOffset(14, 38),
			BackgroundColor3 = C.off,
			BackgroundTransparency = 0.25,
			BorderSizePixel = 0
		}, row)
		corner(track, 2)

		local fill = make("Frame", {
			Size = UDim2.fromScale(0, 1),
			BackgroundColor3 = C.ACCENT,
			BorderSizePixel = 0
		}, track)
		corner(fill, 2)

		local hit = make("TextButton", {
			Size = UDim2.new(1, -28, 0, 24),
			Position = UDim2.fromOffset(14, 28),
			BackgroundTransparency = 1,
			Text = ""
		}, row)

		local curVal = default

		local function setValue(v, silent)
			local clamped = math.clamp(v, min, max)
			curVal = isFloat and (math.floor(clamped * 100 + 0.5) / 100) or math.floor(clamped + 0.5)
			local a = (curVal - min) / (max - min)
			fill.Size = UDim2.fromScale(math.clamp(a, 0, 1), 1)
			valueLabel.Text = tostring(curVal) .. (suffix or "")
			if not silent and callback then callback(curVal) end
			if not isSyncingUI and AutoSaveConfig then
				AutoSaveConfig()
			end
		end

		local function fromX(x)
			if track.AbsoluteSize.X <= 0 then return end
			setValue(min + (max - min) * math.clamp(
				(x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1
			))
		end

		local draggingSlider = false
		hit.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				draggingSlider = true
				playEngineSound(1.25, 0.15)
				fromX(input.Position.X)
			end
		end)

		UIS.InputChanged:Connect(function(input)
			if draggingSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
				fromX(input.Position.X)
			end
		end)

		UIS.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
				draggingSlider = false
			end
		end)

		setValue(default, true)
		registerSearchable(row, getPageName(col), {title})

		return {
			Row = row,
			SetValue = function(v) setValue(v, false) end,
			GetValue = function() return curVal end
		}
	end

	local function dropdownRow(col, order, title, options, defaultOption, callback)
		local row = make("Frame", {
			Size = UDim2.new(1, 0, 0, 44),
			BackgroundColor3 = C.row,
			BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
			BorderSizePixel = 0,
			LayoutOrder = order
		}, col)
		corner(row, 9)
		make("UIStroke", {Color = C.stroke, Transparency = 0.45, Thickness = 1}, row)

		make("TextLabel", {
			Size = UDim2.new(0.5, -14, 1, 0),
			Position = UDim2.fromOffset(14, 0),
			BackgroundTransparency = 1,
			Text = title,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Left
		}, row)

		local currentOptions = {}
		for i, o in ipairs(options or {}) do
			currentOptions[i] = o
		end
		if #currentOptions == 0 then
			currentOptions = {"None"}
		end

		local selected = defaultOption or currentOptions[1]
		local optIndex = 1
		for i, o in ipairs(currentOptions) do
			if o == selected then
				optIndex = i
				break
			end
		end

		local dropBtn = make("TextButton", {
			Size = UDim2.new(0.44, -10, 0, 26),
			Position = UDim2.new(0.54, 0, 0.5, -13),
			BackgroundColor3 = C.chip,
			BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
			Text = tostring(selected) .. " v",
			Font = Enum.Font.GothamBold,
			TextSize = 11,
			TextColor3 = C.ACCENT,
			BorderSizePixel = 0,
			AutoButtonColor = false
		}, row)
		corner(dropBtn, 6)
		outline(dropBtn)

		local function setSelected(opt, silent)
			selected = opt
			for i, o in ipairs(currentOptions) do
				if o == opt then
					optIndex = i
					break
				end
			end
			dropBtn.Text = tostring(selected) .. " v"
			if not silent then
				playEngineSound(1.36, 0.2)
				if callback then callback(selected) end
			end
			if not isSyncingUI and AutoSaveConfig then
				AutoSaveConfig()
			end
		end

		local function setOptions(newOpts, preferred)
			currentOptions = {}
			for i, o in ipairs(newOpts or {}) do
				currentOptions[i] = o
			end
			if #currentOptions == 0 then
				currentOptions = {"None"}
			end
			local nextSel = currentOptions[1]
			if preferred then
				for _, o in ipairs(currentOptions) do
					if o == preferred then
						nextSel = preferred
						break
					end
				end
			end
			setSelected(nextSel, true)
		end

		dropBtn.MouseButton1Click:Connect(function()
			optIndex = optIndex + 1
			if optIndex > #currentOptions then optIndex = 1 end
			setSelected(currentOptions[optIndex], false)
		end)

		registerSearchable(row, getPageName(col), {title, tostring(defaultOption)})

		return {
			Row = row,
			SetSelected = function(opt) setSelected(opt, false) end,
			GetSelected = function() return selected end,
			SetOptions = setOptions
		}
	end

	-- SINGLE ACTION BUTTON (TRANSPARENT GLASS + CLICK SOUND)
	local function buttonRow(col, order, text, color, callback)
		local b = make("TextButton", {
			Size = UDim2.new(1, 0, 0, 38),
			BackgroundColor3 = color or C.row,
			BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
			Text = text,
			Font = Enum.Font.GothamBold,
			TextSize = 12,
			TextColor3 = C.text,
			AutoButtonColor = false,
			BorderSizePixel = 0,
			LayoutOrder = order
		}, col)
		corner(b, 9)
		make("UIStroke", {Color = C.stroke, Transparency = 0.45, Thickness = 1}, b)
		b.MouseButton1Click:Connect(function()
			playEngineSound(1.4, 0.22)
			if callback then callback() end
		end)
		registerSearchable(b, getPageName(col), {text})
		return b
	end

	-- 1. COMBAT TAB
	local combatTab = newTab("Combat", 1)
	local combatLeft = column(combatTab, 0, 0.5, "AIMBOT & SILENT AIM")
	local combatRight = column(combatTab, 0.5, 0.5, "KILL & KNIFE")

	ctrls.Aimbot = toggleRow(combatLeft, 1, "Aimbot", nil, nil, function(v) Config.Aimbot = v end, Config.Aimbot)
	ctrls.AutoShoot = toggleRow(combatLeft, 2, "Auto Shoot", nil, nil, function(v) Config.AutoShoot = v end, Config.AutoShoot)
	ctrls.SilentAim = toggleRow(combatLeft, 3, "Silent Aim", nil, nil, function(v) Config.SilentAim = v end, Config.SilentAim)
	ctrls.ProjectileSpeed = sliderRow(combatLeft, 4, "Projectile Speed", 40, 400, Config.ProjectileSpeed, " st/s", function(v) Config.ProjectileSpeed = v end)
	ctrls.AimTargetPart = dropdownRow(combatLeft, 5, "Aim Target", {"Head", "Torso", "Root"}, Config.AimTargetPart, function(v) Config.AimTargetPart = v end)
	ctrls.GrabGunAuto = toggleRow(combatLeft, 6, "Auto Grab Gun", nil, nil, function(v) Config.GrabGunAuto = v end, Config.GrabGunAuto)
	buttonRow(combatLeft, 7, "GET GUN", C.row, Actions.GetGun)
	ctrls.ShowFOV = toggleRow(combatLeft, 8, "Show FOV", nil, nil, function(v) Config.ShowFOV = v end, Config.ShowFOV)
	ctrls.FOVRadius = sliderRow(combatLeft, 9, "FOV Radius", 50, 700, Config.FOVRadius, " px", function(v) Config.FOVRadius = v end)
	ctrls.GunGrabDist = sliderRow(combatLeft, 10, "Grab Gun Range", 25, 1500, Config.GunGrabDist, " studs", function(v) Config.GunGrabDist = v end)

	buttonRow(combatRight, 1, "KILL SHERIFF", C.row, Actions.KillSheriff)
	buttonRow(combatRight, 2, "KILL MURDER", C.row, Actions.KillMurder)
	buttonRow(combatRight, 3, "KILL ALL", C.bad, Actions.KillAll)
	ctrls.KillAura = toggleRow(combatRight, 4, "Kill Aura", nil, nil, function(v) Config.KillAura = v end, Config.KillAura)
	ctrls.KillMode = dropdownRow(combatRight, 5, "Kill Mode", {"Legit", "Blatant", "Throw"}, Config.KillMode, function(v) Config.KillMode = v end)
	ctrls.KnifeSilentAim = toggleRow(combatRight, 6, "Knife Silent Aim", nil, nil, function(v) Config.KnifeSilentAim = v end, Config.KnifeSilentAim)
	ctrls.AutoSilentKnife = toggleRow(combatRight, 7, "Auto Throw Knife", nil, nil, function(v) Config.AutoSilentKnife = v end, Config.AutoSilentKnife)
	ctrls.AuraRange = sliderRow(combatRight, 8, "Aura Range", 5, 45, Config.AuraRange, " studs", function(v) Config.AuraRange = v end)
	ctrls.ShowAuraRing = toggleRow(combatRight, 9, "Aura Ring", nil, nil, function(v) Config.ShowAuraRing = v end, Config.ShowAuraRing)
	ctrls.ProximityKnife = toggleRow(combatRight, 10, "Proximity Alert", nil, nil, function(v) Config.ProximityKnife = v end, Config.ProximityKnife)
	ctrls.KnifeProxDist = sliderRow(combatRight, 11, "Proximity Range", 5, 50, Config.KnifeProxDist, " studs", function(v) Config.KnifeProxDist = v end)
	ctrls.FollowMurderer = toggleRow(combatRight, 12, "Follow Murder", nil, nil, function(v) Config.FollowMurderer = v end, Config.FollowMurderer)
	ctrls.FollowDist = sliderRow(combatRight, 13, "Follow Distance", 8, 40, Config.FollowDist, " studs", function(v) Config.FollowDist = v end)

	-- 2. AUTOFARM TAB
	local farmTab = newTab("AutoFarm", 2)
	local farmLeft = column(farmTab, 0, 0.5, "EVENT & COIN FARMING")
	local farmRight = column(farmTab, 0.5, 0.5, "MOVEMENT, SAFETY & TIMING")

	ctrls.AutoFarmEnabled = toggleRow(farmLeft, 1, "Enable AutoFarm (Coins)", nil, nil, function(state)
		Config.AutoFarmEnabled = state
		AutoFarm.Enabled = state
		if state then
			if AutoFarm.Connection then
				pcall(task.cancel, AutoFarm.Connection)
				AutoFarm.Connection = nil
			end
			AutoFarm.Connection = task.spawn(farmLoop)
			SendNotification("AutoFarm", "Started!", 2)
		else
			if AutoFarm.Connection then
				pcall(task.cancel, AutoFarm.Connection)
				AutoFarm.Connection = nil
			end
			SendNotification("AutoFarm", "Stopped!", 2)
		end
	end, Config.AutoFarmEnabled)

	ctrls.AutoFarmEgg = toggleRow(farmLeft, 2, "Enable Rare Egg AutoFarm", nil, nil, function(state)
		Config.AutoFarmEgg = state
		AutoFarm.EggEnabled = state
		if state then
			if AutoFarm.EggConnection then
				pcall(task.cancel, AutoFarm.EggConnection)
				AutoFarm.EggConnection = nil
			end
			AutoFarm.EggConnection = task.spawn(eggFarmLoop)
			SendNotification("Egg AutoFarm", "Started collecting eggs!", 2)
		else
			if AutoFarm.EggConnection then
				pcall(task.cancel, AutoFarm.EggConnection)
				AutoFarm.EggConnection = nil
			end
			SendNotification("Egg AutoFarm", "Stopped!", 2)
		end
	end, Config.AutoFarmEgg)

	ctrls.AutoFarmBeachBall = toggleRow(farmLeft, 3, "Enable Beach Ball AutoFarm", nil, nil, function(state)
		Config.AutoFarmBeachBall = state
		AutoFarm.BeachBallEnabled = state
		if state then
			if AutoFarm.BeachBallConnection then
				pcall(task.cancel, AutoFarm.BeachBallConnection)
				AutoFarm.BeachBallConnection = nil
			end
			task.spawn(function()
				pcall(function()
					loadstring(game:HttpGet("https://raw.githubusercontent.com/NoovaScripts/roblox/refs/heads/main/beachballfarm"))()
				end)
			end)
			AutoFarm.BeachBallConnection = task.spawn(beachBallFarmLoop)
			SendNotification("AutoFarm", "Beach Ball farm started!", 2)
		else
			if AutoFarm.BeachBallConnection then
				pcall(task.cancel, AutoFarm.BeachBallConnection)
				AutoFarm.BeachBallConnection = nil
			end
			SendNotification("AutoFarm", "Beach Ball farm stopped!", 2)
		end
	end, Config.AutoFarmBeachBall)

	ctrls.BagFullStop = toggleRow(farmLeft, 4, "Bag Full Auto-Stop", nil, nil, function(v)
		Config.BagFullStop = v
	end, Config.BagFullStop)
	ctrls.BagFullAction = dropdownRow(farmLeft, 5, "Bag Full Action", {"Pause", "Reset"}, Config.BagFullAction, function(v)
		Config.BagFullAction = v
	end)
	ctrls.SafeUndergroundFarm = toggleRow(farmLeft, 6, "Safe Underground Offset", nil, nil, function(v)
		Config.SafeUndergroundFarm = v
	end, Config.SafeUndergroundFarm)
	ctrls.AutoEscapeMurderer = toggleRow(farmLeft, 7, "Auto-Escape Murderer", nil, nil, function(v)
		Config.AutoEscapeMurderer = v
	end, Config.AutoEscapeMurderer)
	ctrls.EscapeMurdererDist = sliderRow(farmLeft, 8, "Escape Radius", 10, 60, Config.EscapeMurdererDist, " studs", function(v)
		Config.EscapeMurdererDist = v
	end)

	ctrls.AutoFarmMode = dropdownRow(farmRight, 1, "Movement Mode", {"Teleport", "Smooth", "Walk"}, Config.AutoFarmMode, function(mode)
		Config.AutoFarmMode = mode
		AutoFarm.Mode = mode
	end)
	ctrls.AutoFarmTeleportDelay = sliderRow(farmRight, 2, "Teleport Delay", 0, 1, Config.AutoFarmTeleportDelay, " s", function(value)
		Config.AutoFarmTeleportDelay = value
		AutoFarm.TeleportDelay = value
	end, true)
	ctrls.AutoFarmMoveSpeed = sliderRow(farmRight, 3, "Smooth Move Speed", 20, 200, Config.AutoFarmMoveSpeed, "", function(value)
		Config.AutoFarmMoveSpeed = value
		AutoFarm.MoveSpeed = value
	end)
	ctrls.AutoFarmWalkSpeed = sliderRow(farmRight, 4, "Walk Speed", 16, 100, Config.AutoFarmWalkSpeed, "", function(value)
		Config.AutoFarmWalkSpeed = value
		AutoFarm.WalkSpeed = value
	end)
	ctrls.AutoFarmInterval = sliderRow(farmRight, 5, "Check Interval", 0.1, 2, Config.AutoFarmInterval, " s", function(value)
		Config.AutoFarmInterval = value
		AutoFarm.CoinCheckInterval = value
	end, true)

	-- 3. VISUALS TAB
	local visualsTab = newTab("Visuals", 3)
	local visualsLeft = column(visualsTab, 0, 0.5, "HIGHLIGHTI & BOX ESP")
	local visualsRight = column(visualsTab, 0.5, 0.5, "WORLD, HUD & ALERTS")

	ctrls.HighlightIESP = toggleRow(visualsLeft, 1, "HighlightI ESP", nil, nil, function(v)
		Config.HighlightIESP = v
		UpdateESPVisuals()
	end, Config.HighlightIESP)
	ctrls.BoxESP = toggleRow(visualsLeft, 2, "Box ESP", nil, nil, function(v)
		Config.BoxESP = v
		UpdateESPVisuals()
	end, Config.BoxESP)
	ctrls.HealthBarESP = toggleRow(visualsLeft, 3, "Health Bar ESP", nil, nil, function(v)
		Config.HealthBarESP = v
		UpdateESPVisuals()
	end, Config.HealthBarESP)
	ctrls.NameESP = toggleRow(visualsLeft, 4, "Name, Dist & Weapon ESP", nil, nil, function(v)
		Config.NameESP = v
		UpdateESPVisuals()
	end, Config.NameESP)
	ctrls.TracerESP = toggleRow(visualsLeft, 5, "Tracer ESP", nil, nil, function(v)
		Config.TracerESP = v
		UpdateESPVisuals()
	end, Config.TracerESP)
	ctrls.ESPAlerts = toggleRow(visualsLeft, 6, "Murderer Alerts", nil, nil, function(v)
		Config.ESPAlerts = v
	end, Config.ESPAlerts)

	ctrls.RoundHUD = toggleRow(visualsRight, 1, "Round Timer & Alive HUD", nil, nil, function(v)
		Config.RoundHUD = v
		if hudFrame then hudFrame.Visible = v end
	end, Config.RoundHUD)
	ctrls.GunDropESP = toggleRow(visualsRight, 2, "GunDrop Highlight", nil, nil, function(v)
		Config.GunDropESP = v
		UpdateGunDropESP()
	end, Config.GunDropESP)
	ctrls.CoinESP = toggleRow(visualsRight, 3, "Coin ESP", nil, nil, function(v)
		Config.CoinESP = v
		if not v then clearCoinESP() end
	end, Config.CoinESP)
	ctrls.FreeXRay = toggleRow(visualsRight, 4, "Free X-Ray", nil, nil, function(v)
		Config.FreeXRay = v
		setFreeXRayEnabled(v)
	end, Config.FreeXRay)
	ctrls.ESPDistanceMax = sliderRow(visualsRight, 5, "Coin ESP Distance", 50, 1000, Config.ESPDistanceMax, " studs", function(v)
		Config.ESPDistanceMax = v
	end)

	-- 4. TELEPORTS TAB
	local teleTab = newTab("Teleports", 4)
	local teleLeft = column(teleTab, 0, 0.44, "QUICK TELEPORTS")
	local teleRight = column(teleTab, 0.44, 0.56, "PLAYERS")

	buttonRow(teleLeft, 1, "TP MURDERER", C.row, Actions.TeleportToMurderer)
	buttonRow(teleLeft, 2, "TP SHERIFF", C.row, Actions.TeleportToSheriff)
	buttonRow(teleLeft, 3, "TP MAP", C.row, Actions.TeleportToActiveMap)
	buttonRow(teleLeft, 4, "TP LOBBY", C.row, Actions.TeleportToLobby)
	buttonRow(teleLeft, 5, "REFRESH PLAYERS", C.row, function()
		UpdateRolesESP()
		RefreshTeleportPlayerBanners()
		UpdateTeleportPlayerBannerStats()
		SendNotification("Teleports", "Refreshed player list.", 1.8)
	end)

	local avatarCache = {}
	local teleportBannerEntries = {}

	local function loadPlayerHeadshotAsync(p, imgLabel)
		if not p or not imgLabel then return end
		if avatarCache[p.UserId] then
			if imgLabel and imgLabel.Parent then
				imgLabel.Image = avatarCache[p.UserId]
			end
			return
		end
		task.spawn(function()
			local ok, thumb = pcall(function()
				return Players:GetUserThumbnailAsync(
					p.UserId,
					Enum.ThumbnailType.HeadShot,
					Enum.ThumbnailSize.Size100x100
				)
			end)
			if ok and thumb then
				avatarCache[p.UserId] = thumb
				if imgLabel and imgLabel.Parent then
					imgLabel.Image = thumb
				end
			end
		end)
	end

	local function getRoleBadgeStyle(roleName, alive)
		if not alive then
			return "[DEAD]", C.sub, Color3.fromRGB(42, 34, 46)
		end
		if roleName == "Murderer" then
			return "MURDERER", C.bad, Color3.fromRGB(58, 20, 28)
		elseif roleName == "Sheriff" then
			return "SHERIFF", Color3.fromRGB(96, 165, 250), Color3.fromRGB(20, 36, 58)
		end
		return "INNOCENT", C.good, Color3.fromRGB(20, 48, 38)
	end

	UpdateTeleportPlayerBannerStats = function()
		local myRoot = getRootPart(LocalPlayer and LocalPlayer.Character)
		for _, entry in ipairs(teleportBannerEntries) do
			local p = entry.player
			if p and p.Parent and entry.banner and entry.banner.Parent then
				local alive = isPlayerAlive(p)
				local role = getPlayerRole(p)
				local badgeText, badgeCol, badgeBg = getRoleBadgeStyle(role, alive)

				local distStr = ""
				if alive and myRoot and p.Character then
					local tRoot = getRootPart(p.Character)
					if tRoot then
						distStr = " · " .. tostring(math.floor((myRoot.Position - tRoot.Position).Magnitude)) .. "m"
					end
				end

				entry.roleBadge.Text = badgeText
				entry.roleBadge.TextColor3 = badgeCol
				entry.roleBadge.BackgroundColor3 = badgeBg
				entry.roleStroke.Color = badgeCol
				entry.subLabel.Text = "@" .. p.Name .. distStr
				entry.bannerStroke.Color = (role == "Murderer" and alive) and C.bad
					or ((role == "Sheriff" and alive) and Color3.fromRGB(96, 165, 250) or C.stroke)
			end
		end
	end

	RefreshTeleportPlayerBanners = function()
		for _, child in ipairs(teleRight:GetChildren()) do
			if child:IsA("Frame") or child:IsA("TextLabel") then
				pcall(function() child:Destroy() end)
			end
		end
		teleportBannerEntries = {}

		local otherPlayers = {}
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer then
				table.insert(otherPlayers, p)
			end
		end

		table.sort(otherPlayers, function(a, b)
			local ra, rb = getPlayerRole(a), getPlayerRole(b)
			local pa = (ra == "Murderer" and 1) or (ra == "Sheriff" and 2) or 3
			local pb = (rb == "Murderer" and 1) or (rb == "Sheriff" and 2) or 3
			if pa ~= pb then return pa < pb end
			return string.lower(a.Name) < string.lower(b.Name)
		end)

		if #otherPlayers == 0 then
			local emptyLbl = make("TextLabel", {
				Name = "NoOtherPlayers",
				Size = UDim2.new(1, 0, 0, 44),
				BackgroundColor3 = C.row,
				BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
				Text = "No other players in server",
				Font = Enum.Font.GothamBold,
				TextSize = 11,
				TextColor3 = C.sub,
				BorderSizePixel = 0,
				LayoutOrder = 1
			}, teleRight)
			corner(emptyLbl, 9)
			return
		end

		for idx, p in ipairs(otherPlayers) do
			local banner = make("Frame", {
				Name = "PlayerBanner_" .. tostring(p.UserId),
				Size = UDim2.new(1, 0, 0, 52),
				BackgroundColor3 = C.row,
				BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
				BorderSizePixel = 0,
				LayoutOrder = idx
			}, teleRight)
			corner(banner, 10)

			local bannerStroke = make("UIStroke", {
				Color = C.stroke,
				Transparency = 0.35,
				Thickness = 1.2
			}, banner)

			local avImg = make("ImageLabel", {
				Name = "BannerAvatar",
				Size = UDim2.fromOffset(38, 38),
				Position = UDim2.fromOffset(8, 7),
				BackgroundColor3 = C.chip,
				BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
				Image = "",
				ScaleType = Enum.ScaleType.Crop,
				BorderSizePixel = 0
			}, banner)
			corner(avImg, 19)
			make("UIStroke", {Color = C.ACCENT, Thickness = 1.2, Transparency = 0.35}, avImg)
			loadPlayerHeadshotAsync(p, avImg)

			make("TextLabel", {
				Name = "BannerDisplayName",
				Size = UDim2.new(1, -142, 0, 16),
				Position = UDim2.fromOffset(52, 7),
				BackgroundTransparency = 1,
				Text = p.DisplayName,
				Font = Enum.Font.GothamBold,
				TextSize = 11,
				TextColor3 = C.text,
				TextXAlignment = Enum.TextXAlignment.Left,
				TextTruncate = Enum.TextTruncate.AtEnd
			}, banner)

			local subLbl = make("TextLabel", {
				Name = "BannerUserAndDist",
				Size = UDim2.new(1, -142, 0, 13),
				Position = UDim2.fromOffset(52, 23),
				BackgroundTransparency = 1,
				Text = "@" .. p.Name,
				Font = Enum.Font.Gotham,
				TextSize = 9,
				TextColor3 = C.sub,
				TextXAlignment = Enum.TextXAlignment.Left,
				TextTruncate = Enum.TextTruncate.AtEnd
			}, banner)

			local roleBadge = make("TextLabel", {
				Name = "BannerRoleBadge",
				Size = UDim2.fromOffset(76, 15),
				Position = UDim2.fromOffset(52, 36),
				BackgroundColor3 = C.chip,
				BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
				Text = "INNOCENT",
				Font = Enum.Font.GothamBlack,
				TextSize = 8,
				TextColor3 = C.good,
				BorderSizePixel = 0
			}, banner)
			corner(roleBadge, 5)

			local roleStroke = make("UIStroke", {
				Color = C.good,
				Thickness = 1,
				Transparency = 0.35
			}, roleBadge)

			local tpBtn = make("TextButton", {
				Name = "BannerTPBtn",
				Size = UDim2.fromOffset(38, 28),
				Position = UDim2.new(1, -46, 0.5, -14),
				BackgroundColor3 = C.chip,
				BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
				Text = "TP",
				Font = Enum.Font.GothamBlack,
				TextSize = 10,
				TextColor3 = C.ACCENT,
				BorderSizePixel = 0,
				AutoButtonColor = false
			}, banner)
			corner(tpBtn, 7)
			outline(tpBtn)

			tpBtn.MouseButton1Click:Connect(function()
				playEngineSound(1.4, 0.22)
				Actions.TeleportToPlayer(p)
			end)

			table.insert(teleportBannerEntries, {
				player = p,
				banner = banner,
				bannerStroke = bannerStroke,
				roleBadge = roleBadge,
				roleStroke = roleStroke,
				subLabel = subLbl
			})

			registerSearchable(banner, "Teleports", {p.Name, p.DisplayName, getPlayerRole(p), "teleport"})
		end

		UpdateTeleportPlayerBannerStats()
	end

	RefreshTeleportPlayerBanners()
	table.insert(activeConnections, Players.PlayerAdded:Connect(function()
		task.defer(RefreshTeleportPlayerBanners)
	end))
	table.insert(activeConnections, Players.PlayerRemoving:Connect(function()
		task.defer(RefreshTeleportPlayerBanners)
	end))

	-- 5. TROLLING TAB
	local trollTab = newTab("Trolling", 5)
	local trollLeft = column(trollTab, 0, 0.5, "FLING TARGETS")
	local trollRight = column(trollTab, 0.5, 0.5, "FLING & TROLL SETTINGS")

	buttonRow(trollLeft, 1, "FLING MURDER", C.row, Actions.FlingMurder)
	buttonRow(trollLeft, 2, "FLING SHERIFF", C.row, Actions.FlingSheriff)

	local flingPlayerDropdown = dropdownRow(trollLeft, 3, "Target Player", {"None"}, "None", function(v)
		selectedFlingPlayerName = v
	end)

	buttonRow(trollLeft, 4, "FLING TARGET", C.row, Actions.FlingSelected)
	ctrls.LoopFlingTarget = toggleRow(trollLeft, 5, "Loop Fling Target", nil, nil, function(v)
		Config.LoopFlingTarget = v
	end, Config.LoopFlingTarget)
	buttonRow(trollLeft, 6, "REFRESH LIST", C.row, function()
		RefreshFlingPlayerList()
		SendNotification("Fling", "Refreshed target list.", 2)
	end)

	RefreshFlingPlayerList = function()
		local names = {}
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer then
				table.insert(names, p.Name)
			end
		end
		if #names == 0 then
			names = {"None"}
		end
		flingPlayerDropdown.SetOptions(names, selectedFlingPlayerName)
		selectedFlingPlayerName = flingPlayerDropdown.GetSelected()
	end

	RefreshFlingPlayerList()
	table.insert(activeConnections, Players.PlayerAdded:Connect(RefreshFlingPlayerList))
	table.insert(activeConnections, Players.PlayerRemoving:Connect(RefreshFlingPlayerList))

	ctrls.FlingPower = sliderRow(trollRight, 1, "Fling Power", 35, 300, Config.FlingPower, "", function(v) Config.FlingPower = v end)
	buttonRow(trollRight, 2, "ANNOUNCE ROLES IN CHAT", C.row, Actions.AnnounceRolesInChat)

	-- 6. EMOTES TAB
	local emotesTab = newTab("Emotes", 6)
	local emotesLeft = column(emotesTab, 0, 0.44, "EMOTE CONTROLS")
	local emotesRight = column(emotesTab, 0.44, 0.56, "ANIMATIONS")

	ctrls.EmoteAutoStop = toggleRow(emotesLeft, 1, "Stop on Walk / Jump", nil, nil, function(v)
		Config.EmoteAutoStop = v
		emoteAutoStop = v
		if v and currentEmoteTrack then
			bindEmoteAutoStop(getHumanoid(LocalPlayer and LocalPlayer.Character))
		elseif not v then
			if emoteMoveConn then
				pcall(function() emoteMoveConn:Disconnect() end)
				emoteMoveConn = nil
			end
			if emoteStateConn then
				pcall(function() emoteStateConn:Disconnect() end)
				emoteStateConn = nil
			end
		end
	end, Config.EmoteAutoStop)

	buttonRow(emotesLeft, 2, "STOP EMOTE", C.bad, Actions.StopEmote)

	for idx, emote in ipairs(EMOTES) do
		buttonRow(emotesRight, idx, "PLAY · " .. string.upper(emote.name), C.row, function()
			Actions.PlayEmote(emote.id, emote.name)
		end)
	end

	-- 7. MISC TAB (MOVEMENT + PROTECTION + SERVER)
	local miscTab = newTab("Misc", 7)
	local miscLeft = column(miscTab, 0, 0.5, "MOVEMENT & WORLD")
	local miscRight = column(miscTab, 0.5, 0.5, "PROTECTION & SERVER")

	ctrls.FakeDead = toggleRow(miscLeft, 1, "Fake Dead / Lay Down", nil, nil, function(v)
		Config.FakeDead = v
		setFakeDeadState(v)
	end, Config.FakeDead)
	ctrls.Spinbot = toggleRow(miscLeft, 2, "Spinbot", nil, nil, function(v)
		Config.Spinbot = v
	end, Config.Spinbot)
	ctrls.SpinSpeed = sliderRow(miscLeft, 3, "Spin Speed", 5, 80, Config.SpinSpeed, "", function(v)
		Config.SpinSpeed = v
	end)
	ctrls.SpeedEnabled = toggleRow(miscLeft, 4, "Speed", nil, nil, function(v) Config.SpeedEnabled = v end, Config.SpeedEnabled)
	ctrls.SpeedValue = sliderRow(miscLeft, 5, "Walk Speed", 16, 60, Config.SpeedValue, "", function(v) Config.SpeedValue = v end)
	ctrls.JumpEnabled = toggleRow(miscLeft, 6, "Jump Boost", nil, nil, function(v) Config.JumpEnabled = v end, Config.JumpEnabled)
	ctrls.JumpValue = sliderRow(miscLeft, 7, "Jump Power", 50, 100, Config.JumpValue, "", function(v) Config.JumpValue = v end)
	ctrls.InfiniteJump = toggleRow(miscLeft, 8, "Infinite Jump", nil, nil, function(v) Config.InfiniteJump = v end, Config.InfiniteJump)
	ctrls.FlyEnabled = toggleRow(miscLeft, 9, "Fly", nil, nil, function(v)
		Config.FlyEnabled = v
		if not v then stopFlyPhysics() end
	end, Config.FlyEnabled)
	ctrls.FlySpeed = sliderRow(miscLeft, 10, "Fly Speed", 20, 120, Config.FlySpeed, "", function(v) Config.FlySpeed = v end)
	ctrls.WallHop = toggleRow(miscLeft, 11, "Wall Hop", nil, nil, function(v) Config.WallHop = v end, Config.WallHop)
	ctrls.WallHopBoost = sliderRow(miscLeft, 12, "Wall Hop Power", 25, 110, Config.WallHopBoost, "", function(v) Config.WallHopBoost = v end)
	ctrls.Noclip = toggleRow(miscLeft, 13, "Noclip", nil, nil, function(v) Config.Noclip = v end, Config.Noclip)
	ctrls.Fullbright = toggleRow(miscLeft, 14, "Fullbright", nil, nil, function(v)
		Config.Fullbright = v
		if not v then
			Lighting.Ambient = Color3.fromRGB(128, 128, 128)
			Lighting.Brightness = 1
		end
	end, Config.Fullbright)
	ctrls.NoFog = toggleRow(miscLeft, 15, "No Fog", nil, nil, function(v)
		Config.NoFog = v
		if not v then Lighting.FogEnd = 1000 end
	end, Config.NoFog)
	ctrls.DisableParticles = toggleRow(miscLeft, 16, "No Particles", nil, nil, function(v) Config.DisableParticles = v end, Config.DisableParticles)

	ctrls.AntiFling = toggleRow(miscRight, 1, "Anti-Fling", nil, nil, function(v) Config.AntiFling = v end, Config.AntiFling)
	ctrls.AntiAFK = toggleRow(miscRight, 2, "Anti-AFK", nil, nil, function(v) Config.AntiAFK = v end, Config.AntiAFK)
	buttonRow(miscRight, 3, "RESET CHARACTER", C.row, Actions.ResetCharacter)
	buttonRow(miscRight, 4, "REJOIN SERVER", C.row, Actions.RejoinServer)
	buttonRow(miscRight, 5, "SERVER HOP", C.row, Actions.ServerHopRandom)
	buttonRow(miscRight, 6, "LOW POP HOP", C.row, Actions.ServerHopLowPop)
	buttonRow(miscRight, 7, "UNLOAD SCRIPT", C.bad, Actions.Unload)

	-- 8. SETTINGS TAB (ALERTS + APPEARANCE + COLOURS)
	local settingsTab = newTab("Settings", 8)
	local settingsLeft = column(settingsTab, 0, 0.5, "ALERTS, HUB & COLOURS")
	local settingsRight = column(settingsTab, 0.5, 0.5, "GENERAL & APPEARANCE")

	ctrls.RoleReveals = toggleRow(settingsLeft, 1, "Role Alerts", nil, nil, function(v) Config.RoleReveals = v end, Config.RoleReveals)
	ctrls.GunDropAlert = toggleRow(settingsLeft, 2, "Gun Drop Alert", nil, nil, function(v) Config.GunDropAlert = v end, Config.GunDropAlert)
	buttonRow(settingsLeft, 3, "ANNOUNCE ROLES IN CHAT", C.row, Actions.AnnounceRolesInChat)
	buttonRow(settingsLeft, 4, "COPY DISCORD", C.row, Actions.CopyDiscordInvite)
	buttonRow(settingsLeft, 5, "RESET DEFAULTS", C.row, Actions.ResetDefaults)

	local function toHex(color)
		return string.format("#%02X%02X%02X",
			math.floor(color.R * 255 + 0.5),
			math.floor(color.G * 255 + 0.5),
			math.floor(color.B * 255 + 0.5))
	end

	local function parseHex(value)
		value = value:gsub("#", "")
		if #value ~= 6 or not value:match("^%x%x%x%x%x%x$") then return nil end
		local r = tonumber(value:sub(1, 2), 16)
		local g = tonumber(value:sub(3, 4), 16)
		local b = tonumber(value:sub(5, 6), 16)
		return Color3.fromRGB(r, g, b)
	end

	local toggleBtn
	local toggleStroke

	local function applyThemeColor(key, newColor)
		local oldColor = C[key]
		C[key] = newColor

		for _, obj in ipairs(gui:GetDescendants()) do
			pcall(function()
				if obj:IsA("GuiObject") and obj.BackgroundColor3 == oldColor then
					obj.BackgroundColor3 = newColor
				end
				if (obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox")) and obj.TextColor3 == oldColor then
					obj.TextColor3 = newColor
				end
				if obj:IsA("UIStroke") and obj.Color == oldColor then
					obj.Color = newColor
				end
				if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
					if obj.ImageColor3 == oldColor then obj.ImageColor3 = newColor end
				end
			end)
		end

		for _, tObj in ipairs(allToggles) do
			if tObj.RefreshTheme then
				pcall(tObj.RefreshTheme)
			end
		end

		logo.BackgroundColor3 = C.ACCENT
		logoGradient.Color = ColorSequence.new(C.ACCENT, Color3.fromRGB(157, 116, 190))
		if hudTopLabel and hudTopLabel.Parent then
			hudTopLabel.TextColor3 = C.ACCENT
		end
		if hudStroke and hudStroke.Parent then
			hudStroke.Color = C.stroke
		end
		if panelTitleOuterGlow and panelTitleOuterGlow.Parent then
			panelTitleOuterGlow.TextColor3 = C.ACCENT
		end
		if panelTitleMidGlow and panelTitleMidGlow.Parent then
			panelTitleMidGlow.TextColor3 = C.text
		end
		if panelTitleLabel and panelTitleLabel.Parent then
			panelTitleLabel.TextColor3 = Color3.fromRGB(246, 244, 250)
		end
		if titleGlowGrad and titleGlowGrad.Parent then
			titleGlowGrad.Color = ColorSequence.new({
				ColorSequenceKeypoint.new(0, C.text),
				ColorSequenceKeypoint.new(0.5, C.ACCENT),
				ColorSequenceKeypoint.new(1, C.text)
			})
		end
		if toggleBtn and toggleBtn.Parent then
			toggleBtn.TextColor3 = C.ACCENT
		end
		if toggleStroke and toggleStroke.Parent then
			toggleStroke.Color = C.ACCENT
		end
		setStatus("UPDATED " .. key:upper() .. " COLOUR")
	end

	local colorNames = {
		"bg", "side", "row", "rowHover", "text", "sub",
		"ACCENT", "off", "good", "bad", "stroke", "chip"
	}

	for i, key in ipairs(colorNames) do
		local row = make("Frame", {
			Size = UDim2.new(1, 0, 0, 44),
			BackgroundColor3 = C.row,
			BackgroundTransparency = FEATURE_ROW_TRANSPARENCY,
			BorderSizePixel = 0,
			LayoutOrder = 10 + i
		}, settingsLeft)
		corner(row, 8)
		make("UIStroke", {Color = C.stroke, Transparency = 0.45, Thickness = 1}, row)

		make("TextLabel", {
			Size = UDim2.new(0.42, 0, 1, 0),
			Position = UDim2.fromOffset(10, 0),
			BackgroundTransparency = 1,
			Text = key,
			Font = Enum.Font.GothamBold,
			TextSize = 11,
			TextColor3 = C.text,
			TextXAlignment = Enum.TextXAlignment.Left
		}, row)

		local input = make("TextBox", {
			Size = UDim2.new(0.52, 0, 0, 28),
			Position = UDim2.new(0.45, 0, 0.5, -14),
			BackgroundColor3 = C.chip,
			BackgroundTransparency = FEATURE_CONTROL_TRANSPARENCY,
			Text = toHex(C[key]),
			Font = Enum.Font.GothamBold,
			TextSize = 11,
			TextColor3 = C.text,
			ClearTextOnFocus = false,
			BorderSizePixel = 0
		}, row)
		corner(input, 6)

		input.FocusLost:Connect(function()
			local color = parseHex(input.Text)
			if color then
				applyThemeColor(key, color)
				input.Text = toHex(color)
			else
				input.Text = toHex(C[key])
				setStatus("INVALID HEX COLOUR", C.bad)
			end
		end)
		registerSearchable(row, getPageName(settingsLeft), {key, "color", "colour", "theme"})
	end

	buttonRow(settingsLeft, 25, "RESET COLOURS", C.ACCENT, function()
		for key, color in pairs(Defaults) do
			applyThemeColor(key, color)
		end
		for _, obj in ipairs(settingsLeft:GetDescendants()) do
			if obj:IsA("TextBox") then
				local key = obj.Parent:FindFirstChildWhichIsA("TextLabel")
				if key and C[key.Text] then obj.Text = toHex(C[key.Text]) end
			end
		end
		setStatus("DEFAULT COLOURS RESTORED")
	end)

	buttonRow(settingsLeft, 26, "PINK THEME", C.row, function()
		local theme = {
			ACCENT = Color3.fromRGB(255, 85, 160),
			bg = Color3.fromRGB(24, 12, 25),
			side = Color3.fromRGB(24, 12, 25),
			row = Color3.fromRGB(48, 25, 48),
			rowHover = Color3.fromRGB(65, 32, 62)
		}
		for k, v in pairs(theme) do applyThemeColor(k, v) end
	end)

	buttonRow(settingsLeft, 27, "BLUE THEME", C.row, function()
		local theme = {
			ACCENT = Color3.fromRGB(65, 155, 255),
			bg = Color3.fromRGB(10, 18, 30),
			side = Color3.fromRGB(10, 18, 30),
			row = Color3.fromRGB(20, 35, 55),
			rowHover = Color3.fromRGB(30, 50, 75)
		}
		for k, v in pairs(theme) do applyThemeColor(k, v) end
	end)

	buttonRow(settingsLeft, 28, "PURPLE THEME", C.row, function()
		local theme = {
			ACCENT = Color3.fromRGB(165, 100, 255),
			bg = Color3.fromRGB(18, 13, 29),
			side = Color3.fromRGB(18, 13, 29),
			row = Color3.fromRGB(34, 25, 52),
			rowHover = Color3.fromRGB(48, 34, 72)
		}
		for k, v in pairs(theme) do applyThemeColor(k, v) end
	end)

	local function applyBackgroundImage(source)
		source = tostring(source or ""):match("^%s*(.-)%s*$")
		if source == "" then
			bgImage.Image = ""
			bgImage.Visible = false
			setStatus("BACKGROUND IMAGE CLEARED")
			return
		end

		source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
		if source:find("github.com") and source:find("/blob/") then
			source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
		end

		if source:match("^%d+$") then
			bgImage.Image = "rbxassetid://" .. source
			bgImage.Visible = true
			setStatus("BACKGROUND IMAGE APPLIED")
			return
		elseif source:match("^rbxassetid://") then
			bgImage.Image = source
			bgImage.Visible = true
			setStatus("BACKGROUND IMAGE APPLIED")
			return
		end

		if source:match("^https?://") then
			setStatus("LOADING GITHUB IMAGE...", C.ACCENT)
			task.spawn(function()
				local ok, err = pcall(function()
					if not (writefile and getcustomasset) then
						error("Executor missing writefile/getcustomasset")
					end
					local data = game:HttpGet(source)
					if not data or #data == 0 then
						error("Empty image response")
					end
					local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
					ext = ext:lower()
					if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
						ext = "jpg"
					end
					local fileName = "KerrHub_CustomBG." .. ext
					writefile(fileName, data)
					local assetId = getcustomasset(fileName)
					bgImage.Image = assetId
					bgImage.Visible = true
				end)
				if ok then
					setStatus("GITHUB BACKGROUND APPLIED")
				else
					setStatus("FAILED TO LOAD IMAGE: " .. tostring(err), C.bad)
				end
			end)
			return
		end

		setStatus("INVALID GITHUB URL OR ASSET ID", C.bad)
	end

	local function applyLogoImage(source)
		source = tostring(source or ""):match("^%s*(.-)%s*$")
		if source == "" then
			logoImage.Image = ""
			logoImage.Visible = false
			logoLetter.Visible = true
			logoLetterShadow.Visible = true
			return
		end

		source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
		if source:find("github.com") and source:find("/blob/") then
			source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
		end

		if source:match("^%d+$") then
			logoImage.Image = "rbxassetid://" .. source
			logoImage.Visible = true
			logoLetter.Visible = false
			logoLetterShadow.Visible = false
			return
		elseif source:match("^rbxassetid://") then
			logoImage.Image = source
			logoImage.Visible = true
			logoLetter.Visible = false
			logoLetterShadow.Visible = false
			return
		end

		if source:match("^https?://") then
			task.spawn(function()
				local ok = pcall(function()
					if not (writefile and getcustomasset) then
						error("Executor missing writefile/getcustomasset")
					end
					local data = game:HttpGet(source)
					if not data or #data == 0 then
						error("Empty logo response")
					end
					local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
					ext = ext:lower()
					if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
						ext = "jpg"
					end
					local fileName = "KerrHub_CustomLogo." .. ext
					writefile(fileName, data)
					local assetId = getcustomasset(fileName)
					logoImage.Image = assetId
					logoImage.Visible = true
					logoLetter.Visible = false
					logoLetterShadow.Visible = false
				end)
				if not ok then
					logoImage.Visible = false
					logoLetter.Visible = true
					logoLetterShadow.Visible = true
				end
			end)
		end
	end

	local toggleLogoImage
	local function applyToggleLogoImage(source)
		if not toggleLogoImage then return end
		source = tostring(source or ""):match("^%s*(.-)%s*$")
		if source == "" then
			toggleLogoImage.Image = ""
			toggleLogoImage.Visible = false
			return
		end

		source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
		if source:find("github.com") and source:find("/blob/") then
			source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
		end

		if source:match("^%d+$") then
			toggleLogoImage.Image = "rbxassetid://" .. source
			toggleLogoImage.Visible = true
			return
		elseif source:match("^rbxassetid://") then
			toggleLogoImage.Image = source
			toggleLogoImage.Visible = true
			return
		end

		if source:match("^https?://") then
			task.spawn(function()
				local ok = pcall(function()
					if not (writefile and getcustomasset) then
						error("Executor missing writefile/getcustomasset")
					end
					local data = game:HttpGet(source)
					if not data or #data == 0 then
						error("Empty toggle logo response")
					end
					local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
					ext = ext:lower()
					if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
						ext = "jpg"
					end
					local fileName = "KerrHub_CustomToggleLogo." .. ext
					writefile(fileName, data)
					local assetId = getcustomasset(fileName)
					toggleLogoImage.Image = assetId
					toggleLogoImage.Visible = true
				end)
				if not ok then
					toggleLogoImage.Visible = false
				end
			end)
		end
	end

	sliderRow(settingsRight, 1, "Background Opacity", 10, 100, 65, "%", function(v)
		bgImage.ImageTransparency = 1 - (v / 100)
	end)

	local transparency = 0.14
	sliderRow(settingsRight, 2, "Window Transparency", 0, 75, 14, "%", function(v)
		transparency = v / 100
		window.BackgroundTransparency = transparency
	end)

	sliderRow(settingsRight, 3, "UI Scale", 50, 125, 100, "%", function(v)
		baseScale = v / 100
		scale.Scale = baseScale
	end)

	buttonRow(settingsRight, 4, "RESET APPEARANCE", C.row, function()
		window.BackgroundTransparency = 0.14
		transparency = 0.14
		baseScale = 1
		scale.Scale = baseScale
		applyBackgroundImage(DEFAULT_BG_IMAGE)
		applyLogoImage(DEFAULT_LOGO_IMAGE)
		applyToggleLogoImage(DEFAULT_TOGGLE_LOGO_IMAGE)
		bgImage.ImageTransparency = 0.35
		setStatus("APPEARANCE RESET")
	end)

	buttonRow(settingsRight, 5, "COPY DISCORD", C.row, Actions.CopyDiscordInvite)
	buttonRow(settingsRight, 6, "UNLOAD SCRIPT", C.ACCENT, Actions.Unload)

	-- SYNC UI WITH CONFIG
	SyncUIWithConfig = function()
		isSyncingUI = true
		for key, c in pairs(ctrls) do
			if Config[key] ~= nil then
				if c.SetState then
					c.SetState(Config[key], true)
				elseif c.SetValue then
					c.SetValue(Config[key], true)
				elseif c.SetSelected then
					c.SetSelected(Config[key], true)
				end
			end
		end
		emoteAutoStop = Config.EmoteAutoStop
		if hudFrame then
			hudFrame.Visible = Config.RoundHUD
		end
		isSyncingUI = false
	end

	SyncUIWithConfig()

	-- MENU CONTROLS
	local isOpen = true
	local minimized = false
	local animToken = 0

	local function setOpen(v)
		isOpen = v and true or false
		animToken = animToken + 1
		local token = animToken
		playEngineSound(isOpen and 1.38 or 1.08, 0.2)

		if toggleBtn and toggleBtn.Parent then
			toggleBtn.TextColor3 = isOpen and C.ACCENT or C.sub
		end
		if toggleStroke and toggleStroke.Parent then
			toggleStroke.Color = isOpen and C.ACCENT or C.stroke
		end

		if isOpen then
			window.Visible = true
			scale.Scale = baseScale * 0.92
			TweenService:Create(
				scale,
				TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
				{Scale = baseScale}
			):Play()
		else
			tween(scale, 0.15, {Scale = baseScale * 0.92})
			task.delay(0.15, function()
				if animToken == token and not isOpen then
					window.Visible = false
				end
			end)
		end
	end

	local function setMinimized(v)
		minimized = v
		playEngineSound(v and 1.12 or 1.32, 0.18)
		content.Visible = not v
		sidebar.Visible = not v
		status.Visible = not v
		tween(window, 0.2, {
			Size = v and UDim2.fromOffset(WIN_W, 68) or UDim2.fromOffset(WIN_W, WIN_H)
		})
	end

	toggleBtn = make("TextButton", {
		Name = "KerrHubToggle",
		Size = UDim2.fromOffset(64, 64),
		Position = UDim2.new(0, 18, 0.5, -32),
		BackgroundColor3 = C.row,
		BackgroundTransparency = 0.22,
		Text = "KH",
		Font = Enum.Font.GothamBlack,
		TextSize = 18,
		TextColor3 = C.ACCENT,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		ClipsDescendants = true,
		ZIndex = 50
	}, gui)
	corner(toggleBtn, 16)
	toggleStroke = make("UIStroke", {Color = C.ACCENT, Thickness = 1.5}, toggleBtn)

	toggleLogoImage = make("ImageLabel", {
		Name = "CustomToggleLogo",
		Size = UDim2.fromScale(1, 1),
		Position = UDim2.fromScale(0, 0),
		BackgroundTransparency = 1,
		Image = "",
		ScaleType = Enum.ScaleType.Crop,
		ZIndex = 51,
		Visible = false
	}, toggleBtn)
	corner(toggleLogoImage, 16)

	local toggleDragging = false
	local toggleMoved = false
	local toggleDragStart, toggleStartPos

	toggleBtn.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			toggleDragging = true
			toggleMoved = false
			toggleDragStart = input.Position
			toggleStartPos = toggleBtn.Position
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if toggleDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - toggleDragStart
			if delta.Magnitude > 8 then
				toggleMoved = true
			end
			toggleBtn.Position = UDim2.new(
				toggleStartPos.X.Scale,
				toggleStartPos.X.Offset + delta.X,
				toggleStartPos.Y.Scale,
				toggleStartPos.Y.Offset + delta.Y
			)
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			toggleDragging = false
		end
	end)

	toggleBtn.MouseButton1Click:Connect(function()
		if not toggleMoved then
			setOpen(not isOpen)
		end
		toggleMoved = false
	end)

	minBtn.MouseButton1Click:Connect(function()
		setMinimized(not minimized)
	end)

	closeBtn.MouseButton1Click:Connect(function()
		setOpen(false)
	end)

	searchBox:GetPropertyChangedSignal("Text"):Connect(applySearchFilter)

	table.insert(activeConnections, UIS.InputBegan:Connect(function(input, processed)
		if input.KeyCode == Enum.KeyCode.RightShift then
			setOpen(not isOpen)
			return
		end
		if processed then return end
		if input.KeyCode == Enum.KeyCode.End then
			stopAllAutoFarmLoops()
			stopCurrentEmote()
			if Config.FakeDead then
				Config.FakeDead = false
				setFakeDeadState(false)
			end
			Config.Spinbot = false
			Config.LoopFlingTarget = false
			isFlinging = false
			flingStartedAt = 0
			Config.Aimbot = false
			Config.KillAll1s = false
			Config.KillAura = false
			Config.AutoShoot = false
			Config.AutoSilentKnife = false
			Config.WallHop = false
			Config.FlyEnabled = false
			stopFlyPhysics()
			Config.FreeXRay = false
			setFreeXRayEnabled(false)
			SyncUIWithConfig()
			SendNotification("Kerr Hub", "EMERGENCY STOP: Features halted.", 2)
			return
		elseif input.KeyCode == Enum.KeyCode.Space then
			if Config.WallHop and performWallHop() then
				return
			end
			if Config.InfiniteJump then
				local hum = getHumanoid(LocalPlayer.Character)
				if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
			end
		end
		local obj = binds[input.KeyCode]
		if obj then obj.Toggle() end
	end))

	applyBackgroundImage(DEFAULT_BG_IMAGE)
	applyLogoImage(DEFAULT_LOGO_IMAGE)
	applyToggleLogoImage(DEFAULT_TOGGLE_LOGO_IMAGE)
	showPage("Combat")
	setStatus("READY V 2.0 | RIGHT SHIFT / KH TOGGLE")
	notify("Kerr Hub V 2.0 Loaded!")
	print("KERR HUB V 2.0 LOADED | BY BIYXZND")
	print("DISCORD: " .. DISCORD_INVITE)
	print("RIGHT SHIFT = MENU")

	-- INITIALIZE ESP DRAWINGS & LISTENERS
	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= LocalPlayer then
			CreateDrawings(player)
		end
	end

	table.insert(activeConnections, Players.PlayerAdded:Connect(function(player)
		if player ~= LocalPlayer then
			CreateDrawings(player)
		end
	end))

	table.insert(activeConnections, Workspace.DescendantAdded:Connect(function(child)
		if child.Name == "GunDrop" and Config.GunDropESP then
			task.wait(0.25)
			SetGunDropHighlight(child, true)
		end
	end))

	local lastShootTick = 0
	local lastKnifeTick = 0
	local lastLoopFlingTick = 0
	local lastSafePosition = nil
	local roundStartedFlag = false
	local roundStartTick = 0
	local auraRingPart = nil
	local auraRingGui = nil
	local fovCircle = safeDrawingNew("Circle")
	if fovCircle then
		fovCircle.Thickness = 1.5
		fovCircle.Color = Colors.PurpleAccent
		fovCircle.Filled = false
		fovCircle.Transparency = 0.8
		fovCircle.Visible = false
	end

	local function updateAuraRing(root)
		if not Config.ShowAuraRing or not root then
			if auraRingPart then
				auraRingPart.Transparency = 1
				if auraRingGui then auraRingGui.Enabled = false end
			end
			return
		end

		local diameter = Config.AuraRange * 2

		if not auraRingPart or not auraRingPart.Parent then
			auraRingPart = Instance.new("Part")
			auraRingPart.Name = "KerrHub_AuraRing"
			auraRingPart.Size = Vector3.new(diameter, 0.01, diameter)
			auraRingPart.Anchored = true
			auraRingPart.CanCollide = false
			auraRingPart.CastShadow = false
			auraRingPart.Transparency = 1

			auraRingGui = Instance.new("SurfaceGui")
			auraRingGui.Name = "RingGui"
			auraRingGui.Face = Enum.NormalId.Top
			auraRingGui.AlwaysOnTop = true
			auraRingGui.LightInfluence = 0
			auraRingGui.Adornee = auraRingPart
			auraRingPart.Parent = Workspace
			auraRingGui.Parent = auraRingPart

			local ringFrame = Instance.new("Frame")
			ringFrame.Name = "Circle"
			ringFrame.Size = UDim2.new(1, 0, 1, 0)
			ringFrame.BackgroundColor3 = Colors.PurpleAccent
			ringFrame.BackgroundTransparency = 0.92
			ringFrame.BorderSizePixel = 0
			ringFrame.Parent = auraRingGui

			local cornerObj = Instance.new("UICorner")
			cornerObj.CornerRadius = UDim.new(1, 0)
			cornerObj.Parent = ringFrame

			local strokeObj = Instance.new("UIStroke")
			strokeObj.Color = Colors.PurpleAccent
			strokeObj.Thickness = 2.5
			strokeObj.Transparency = 0.1
			strokeObj.Parent = ringFrame
		end

		if auraRingGui then auraRingGui.Enabled = true end
		auraRingPart.Size = Vector3.new(diameter, 0.01, diameter)
		auraRingPart.CFrame = CFrame.new(root.Position.X, root.Position.Y - 2.85, root.Position.Z)
	end

	local function updateFOVCircle()
		if not fovCircle or not Camera then return end
		if Config.ShowFOV then
			fovCircle.Visible = true
			fovCircle.Radius = Config.FOVRadius
			fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
		else
			fovCircle.Visible = false
		end
	end

	local function updateRoundStatusHUD(isRoundActive, now)
		if not hudFrame then return end
		hudFrame.Visible = Config.RoundHUD
		if not Config.RoundHUD then return end

		if isRoundActive then
			local elapsed = math.max(0, math.floor(now - roundStartTick))
			local mins = math.floor(elapsed / 60)
			local secs = elapsed % 60
			hudTopLabel.Text = string.format("ROUND ACTIVE · %d:%02d", mins, secs)
		else
			hudTopLabel.Text = "ROUND: LOBBY / INTERMISSION"
		end

		local aliveInnocents = 0
		local sheriffAlive = false
		for _, p in ipairs(Players:GetPlayers()) do
			if isPlayerAlive(p) then
				local r = getPlayerRole(p)
				if r == "Sheriff" then
					sheriffAlive = true
				elseif r == "Innocent" then
					aliveInnocents = aliveInnocents + 1
				end
			end
		end

		local gunDropped = (getGunDropPart(getGunDrop()) ~= nil)
		local sheriffStatus = sheriffAlive and "Alive" or (gunDropped and "Gun Dropped!" or "Dead")
		hudSubLabel.Text = "Innocents: " .. tostring(aliveInnocents) .. " | Sheriff: " .. sheriffStatus
	end

	task.spawn(function()
		UpdateRolesESP()
		UpdateGunDropESP()
		UpdateESPVisuals()
		UpdateTeleportPlayerBannerStats()
	end)

	local roleAccumulator = 0
	table.insert(activeConnections, RunService.RenderStepped:Connect(function(dt)
		if not scriptActive then
			RemoveAllESP()
			return
		end
		roleAccumulator = roleAccumulator + (dt or 0)
		if roleAccumulator >= 0.5 then
			roleAccumulator = 0
			task.spawn(UpdateRolesESP)
		end
		UpdateESPVisuals()
	end))

	table.insert(activeConnections, LocalPlayer.CharacterAdded:Connect(function()
		stopFlyPhysics()
		stopCurrentEmote()
		isFlinging = false
		flingStartedAt = 0
		if Config.FakeDead then
			Config.FakeDead = false
			if ctrls.FakeDead then ctrls.FakeDead.Set(false, true) end
		end
	end))

	table.insert(activeConnections, RunService.Stepped:Connect(function()
		if Config.AntiFling and not isFlinging then
			for _, p in ipairs(Players:GetPlayers()) do
				if p ~= LocalPlayer and p.Character then
					for _, part in ipairs(p.Character:GetChildren()) do
						if part:IsA("BasePart") and part.CanCollide then
							part.CanCollide = false
						end
					end
				end
			end
		end
	end))

	table.insert(activeConnections, RunService.Heartbeat:Connect(function(dt)
		local char = LocalPlayer.Character
		local root = getRootPart(char)
		local hum = getHumanoid(char)
		local now = tick()

		if isFlinging and (now - flingStartedAt) > 3.0 then
			isFlinging = false
			flingStartedAt = 0
		end

		local dropObj = getGunDrop()
		local gunDropPart = getGunDropPart(dropObj)
		if gunDropPart then
			local gDist = root and math.floor((root.Position - gunDropPart.Position).Magnitude) or 0
			if Config.GunDropAlert and lastGunDropAlerted ~= gunDropPart then
				lastGunDropAlerted = gunDropPart
				SendNotification("Gun Dropped!", "Sheriff dropped the gun (" .. tostring(gDist) .. "m away)!", 3.5)
			end
		else
			lastGunDropAlerted = nil
		end

		local isRoundActive = (getActiveMap() ~= nil)

		if isRoundActive and not roundStartedFlag then
			roundStartedFlag = true
			roundStartTick = now
			announceRoundStartRoles()
		elseif not isRoundActive then
			roundStartedFlag = false
			roundRolesAnnouncedThisRound = false
		end

		updateRoundStatusHUD(isRoundActive, now)
		updateAuraRing(root)
		updateFOVCircle()
		UpdateTeleportPlayerBannerStats()

		-- MOBILE + PC FLY UPDATE
		updateFlyPhysics(char, root, hum, dt)

		-- SPINBOT ROTATION
		if Config.Spinbot and not isFlinging and not Config.FakeDead and not Config.FlyEnabled and char and root and hum and hum.Health > 0 then
			local spinRate = math.clamp(tonumber(Config.SpinSpeed) or 28, 5, 80)
			local stepDt = math.clamp(dt or 0.016, 0.001, 0.05)
			pcall(function()
				root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(spinRate * 18 * stepDt), 0)
			end)
		end

		-- FAKE DEAD POSE MAINTENANCE
		if Config.FakeDead and not Config.FlyEnabled and char and root and hum and hum.Health > 0 and not isFlinging then
			pcall(function()
				hum.PlatformStand = true
				root.AssemblyLinearVelocity = Vector3.zero
				root.AssemblyAngularVelocity = Vector3.zero
			end)
		end

		-- LOOP FLING TARGET
		if Config.LoopFlingTarget and not isFlinging and (now - lastLoopFlingTick) > 1.25 and selectedFlingPlayerName and selectedFlingPlayerName ~= "None" then
			local targetPlayer = Players:FindFirstChild(selectedFlingPlayerName)
			if targetPlayer and targetPlayer ~= LocalPlayer and targetPlayer.Character and isPlayerAlive(targetPlayer) then
				lastLoopFlingTick = now
				task.spawn(flingCharacter, targetPlayer)
			end
		end

		-- AIMBOT SMOOTH CAMERA LOCK (MURDERER ONLY)
		if Config.Aimbot and Camera and hum and hum.Health > 0 and not isFlinging then
			local aimTarget = getMurdererAimTarget()
			if aimTarget and aimTarget.Character then
				local aimPos = getPredictedTargetPos(aimTarget, Config.AimPrediction ~= false, Config.PingComp == true)
				if aimPos then
					local camPos = Camera.CFrame.Position
					local desiredCF = CFrame.lookAt(camPos, aimPos)
					Camera.CFrame = Camera.CFrame:Lerp(desiredCF, math.clamp((dt or 0.016) * 18, 0.15, 0.85))
				end
			end
		end

		if root and hum and not isFlinging and not Config.FlyEnabled then
			local vel = root.AssemblyLinearVelocity
			local angVel = root.AssemblyAngularVelocity
			local velMag = vel.Magnitude
			local angMag = angVel.Magnitude

			if hum.Health > 0 and hum.FloorMaterial ~= Enum.Material.Air and velMag < 95 and angMag < 35 then
				lastSafePosition = root.CFrame
			end

			if Config.AntiFling and lastSafePosition and not (Config.SafeUndergroundFarm and isAnyAutoFarmActive()) then
				if velMag > 145 or angMag > 90 then
					root.AssemblyLinearVelocity = Vector3.zero
					root.AssemblyAngularVelocity = Vector3.zero
					root.CFrame = lastSafePosition
				end
			end
		end

		if hum and not isFlinging then
			if Config.SpeedEnabled then
				if hum.WalkSpeed ~= Config.SpeedValue then hum.WalkSpeed = Config.SpeedValue end
			elseif not isAnyAutoFarmActive() then
				if hum.WalkSpeed ~= 16 then hum.WalkSpeed = 16 end
			end

			if Config.JumpEnabled then
				if hum.JumpPower ~= Config.JumpValue then hum.JumpPower = Config.JumpValue end
			end
		end

		if Config.WallHop and not Config.FlyEnabled and char and root and hum and hum.Health > 0 and not isFlinging then
			local state = hum:GetState()
			if (state == Enum.HumanoidStateType.Freefall or hum.FloorMaterial == Enum.Material.Air) and root.AssemblyLinearVelocity.Y < 8 then
				performWallHop()
			end
		end

		if (Config.Noclip or Config.FlyEnabled or (Config.SafeUndergroundFarm and isAnyAutoFarmActive())) and char and not isFlinging then
			for _, p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") and p.CanCollide then
					p.CanCollide = false
				end
			end
		end

		if Config.Fullbright then
			Lighting.Ambient = Color3.new(1, 1, 1)
			Lighting.Brightness = 2
		end

		if Config.NoFog then
			Lighting.FogEnd = 1e6
		end

		local murderer = getRolePlayers()

		-- AUTO-ESCAPE MURDERER WHILE FARMING
		if Config.AutoEscapeMurderer and isAnyAutoFarmActive() and root and murderer and murderer.Character and not isFlinging and (now - lastEscapeTick) > 1.2 then
			local mRoot = getRootPart(murderer.Character)
			if mRoot then
				local mDist = (root.Position - mRoot.Position).Magnitude
				if mDist <= (tonumber(Config.EscapeMurdererDist) or 25) then
					lastEscapeTick = now
					local escaped = false
					local activeMap = getActiveMap()
					if activeMap then
						local spawns = activeMap:FindFirstChild("Spawns")
						if spawns then
							local bestSpawn, bestDist = nil, 0
							for _, sp in ipairs(spawns:GetChildren()) do
								if sp:IsA("BasePart") then
									local d = (sp.Position - mRoot.Position).Magnitude
									if d > bestDist then
										bestDist = d
										bestSpawn = sp
									end
								end
							end
							if bestSpawn and bestDist > 30 then
								root.CFrame = bestSpawn.CFrame * CFrame.new(0, 3, 0)
								escaped = true
							end
						end
					end
					if not escaped then
						Actions.TeleportToLobby()
					end
					SendNotification("Auto-Escape", "Evaded Murderer (" .. tostring(math.floor(mDist)) .. "m)!", 2)
				end
			end
		end

		if Config.CoinESP and root then
			local coins = {}
			local seen = {}
			for _, tag in ipairs({"CoinVisual", "Coin"}) do
				for _, v in ipairs(CollectionService:GetTagged(tag)) do
					if v and v.Parent and not v:GetAttribute("Collected") and not v:GetAttribute("Delete") then
						local part = v:IsA("BasePart") and v or v:FindFirstChildWhichIsA("BasePart")
						if part and not seen[part] and part.Transparency < 0.92 then
							seen[part] = true
							table.insert(coins, part)
						end
					end
				end
			end
			for i = 1, math.min(#coins, 25) do
				local c = coins[i]
				local dist = math.floor((root.Position - c.Position).Magnitude)
				if dist <= Config.ESPDistanceMax then
					updateCoinBillboard("coin_" .. i, c, "[COIN] " .. dist .. "m", Colors.AccentYellow)
				end
			end
			for k, bb in pairs(trackedCoinESP) do
				local idx = tonumber(string.sub(k, 6))
				if not idx or idx > math.min(#coins, 25) then
					bb:Destroy()
					trackedCoinESP[k] = nil
				end
			end
		elseif not Config.CoinESP then
			clearCoinESP()
		end

		if Config.GrabGunAuto and root and gunDropPart then
			local dist = (root.Position - gunDropPart.Position).Magnitude
			if dist <= Config.GunGrabDist then
				interactWithGunDrop(gunDropPart, dropObj)
			end
		end

		if Config.AutoShoot and char and root and (now - lastShootTick) > 0.22 then
			local gun = getGunTool(char)
			if gun then
				local target = getClosestGunTarget(true)
				if target and target.Character and isPlayerAlive(target) then
					local aimPos = getPredictedTargetPos(target, Config.AimPrediction ~= false, Config.PingComp == true)
					if aimPos then
						if fireGunAtPosition(gun, root, aimPos) then
							lastShootTick = now
						elseif gun.Parent == char then
							pcall(function() gun:Activate() end)
							lastShootTick = now
						end
					end
				end
			end
		end

		if Config.AutoSilentKnife and char and root and (now - lastKnifeTick) > 0.25 then
			local knife = getKnifeTool(char)
			if knife then
				local remote = getKnifeThrowRemote(knife)
				local target = getSilentAimTarget(nil, Config.FOVRadius, Config.ShowFOV)
				if remote and target and target.Character and isPlayerAlive(target) then
					local originPart = getKnifeOriginPart(knife, root)
					local originCF = (originPart and originPart:IsA("BasePart") and originPart.CFrame) or root.CFrame
					local aimPos = getPredictedTargetPos(target, Config.AimPrediction ~= false, Config.PingComp == true)
					if aimPos and fireKnifeThrowRemote(remote, originCF, aimPos) then
						lastKnifeTick = now
					end
				end
			end
		end

		if Config.KillAura and char and root and (now - lastKnifeTick) > 0.08 then
			local knife = getKnifeTool(char)
			if knife then
				local hitAny = false
				for _, p in ipairs(Players:GetPlayers()) do
					if p ~= LocalPlayer and isPlayerAlive(p) and p.Character then
						local tRoot = getRootPart(p.Character)
						if tRoot and (root.Position - tRoot.Position).Magnitude <= Config.AuraRange then
							if Config.KillMode == "Throw" then
								local remote = getKnifeThrowRemote(knife)
								local originPart = getKnifeOriginPart(knife, root)
								local originCF = (originPart and originPart:IsA("BasePart") and originPart.CFrame) or root.CFrame
								local aimPos = getPredictedTargetPos(p, Config.AimPrediction ~= false, Config.PingComp == true)
								if remote and aimPos and fireKnifeThrowRemote(remote, originCF, aimPos) then
									hitAny = true
								end
							else
								if executeKnifeStrikeOnTarget(knife, root, tRoot) then
									hitAny = true
								end
							end
						end
					end
				end
				if hitAny then
					lastKnifeTick = now
				end
			end
		end

		if Config.FollowMurderer and root and murderer and murderer.Character and not isFlinging then
			local mRoot = getRootPart(murderer.Character)
			if mRoot then
				local dist = (root.Position - mRoot.Position).Magnitude
				if dist > Config.FollowDist then
					local backOffset = -mRoot.CFrame.LookVector * Config.FollowDist
					local dest = mRoot.Position + backOffset
					local stepAlpha = math.clamp((dt or 0.016) * 14, 0.2, 0.9)
					local nextPos = root.Position:Lerp(Vector3.new(dest.X, root.Position.Y, dest.Z), stepAlpha)
					root.CFrame = CFrame.lookAt(nextPos, Vector3.new(mRoot.Position.X, nextPos.Y, mRoot.Position.Z))
				end
			end
		end
	end))

	local function hookPlayerDeath(p)
		table.insert(activeConnections, p.CharacterAdded:Connect(function()
			task.defer(function()
				UpdateESPVisuals()
				UpdateTeleportPlayerBannerStats()
			end)
		end))
	end

	for _, p in ipairs(Players:GetPlayers()) do
		hookPlayerDeath(p)
	end
	table.insert(activeConnections, Players.PlayerAdded:Connect(hookPlayerDeath))

	table.insert(activeConnections, Players.PlayerRemoving:Connect(function(p)
		if p == LocalPlayer then
			RemoveAllESP()
		else
			DestroyDrawings(p)
		end
	end))

	table.insert(activeConnections, LocalPlayer.Idled:Connect(function()
		if Config.AntiAFK then
			pcall(function()
				game:GetService("VirtualUser"):CaptureController()
				game:GetService("VirtualUser"):ClickButton2(Vector2.new())
			end)
		end
	end))

	local function cleanup()
		scriptActive = false
		silentAimHookEnabled = false
		stopAllAutoFarmLoops()
		stopCurrentEmote()
		if Config.FakeDead then
			Config.FakeDead = false
			setFakeDeadState(false)
		end
		Config.Spinbot = false
		Config.LoopFlingTarget = false
		isFlinging = false
		flingStartedAt = 0
		Config.Aimbot = false
		Config.FlyEnabled = false
		stopFlyPhysics()
		Config.FreeXRay = false
		setFreeXRayEnabled(false)
		pcall(function() titleGlowTween:Cancel() end)
		pcall(function() titlePulseTween:Cancel() end)
		pcall(function() titleMidPulseTween:Cancel() end)
		for _, conn in ipairs(activeConnections) do
			pcall(function() conn:Disconnect() end)
		end
		activeConnections = {}
		RemoveAllESP()
		for _, p in ipairs(Players:GetPlayers()) do
			DestroyDrawings(p)
		end
		if fovCircle then safeRemoveDrawing(fovCircle); fovCircle = nil end
		if auraRingPart then pcall(function() auraRingPart:Destroy() end); auraRingPart = nil end
		if soundFolder then pcall(function() soundFolder:Destroy() end) end
		if notifyGui then pcall(function() notifyGui:Destroy() end) end
		if gui then pcall(function() gui:Destroy() end) end
		if espFolder then pcall(function() espFolder:Destroy() end) end
		Lighting.Ambient = Color3.fromRGB(128, 128, 128)
		Lighting.Brightness = 1
		Lighting.FogEnd = 1000
	end

	if getgenv then
		getgenv().KerrHubUnload = cleanup
	end
end

Main()
