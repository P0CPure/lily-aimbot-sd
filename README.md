-- LILY | Aim assist + config UI
-- Client-side only. NOT built or run in Roblox Studio, an executor, or Rivals.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")
local Workspace = game:GetService("Workspace")

-- Unload a previous run of this script before starting a new one.
local ENV = (typeof(getgenv) == "function" and getgenv()) or _G
if typeof(ENV.LilyUnload) == "function" then
	pcall(ENV.LilyUnload)
end

local localPlayer = Players.LocalPlayer
if not localPlayer then
	warn("[LILY] No LocalPlayer. Cannot start.")
	return
end

-- ============ CONFIG ============
local CONFIG = {
	TargetTag = "AimTarget",             -- CollectionService tag for NPC training targets
	IncludePlayers = true,               -- target other players' characters
	TeamCheck = true,                    -- skip same-team players (only when both have a Team)
	ToggleKey = Enum.KeyCode.X,          -- used when Activation = "Toggle"
	UIToggleKey = Enum.KeyCode.RightControl,
	UnloadKey = Enum.KeyCode.End,
	MaxDistance = 500,                   -- studs
	BindName = "LilyAimAssist",
	-- Mouse-move aim is used when the executor provides mousemoverel.
	-- Otherwise the camera is written directly (may conflict with the viewmodel).
	UseMouseMove = true,
}

local settings = {
	Enabled = false,
	FOV = 141,                           -- screen-space radius in pixels
	Smoothness = 8,                      -- higher = slower; 0 = snap
	TargetPart = "Head",
	Activation = "Right Mouse",          -- "Right Mouse" | "Toggle"
}

local HAS_MOUSE_MOVE = typeof(mousemoverel) == "function"

-- ============ STATE ============
local connections = {}
local toggleState = false
local currentTarget = nil
local destroyed = false
local cleanup -- assigned after the GUI is built

local function track(conn)
	table.insert(connections, conn)
	return conn
end

-- ============ GUI PARENT ============
local function getGuiParent()
	local ok, core = pcall(function()
		return game:GetService("CoreGui")
	end)
	if ok and core then
		local probe = Instance.new("Folder")
		local parented = pcall(function()
			probe.Parent = core
		end)
		probe:Destroy()
		if parented then
			return core
		end
	end
	warn("[LILY] CoreGui not accessible, falling back to PlayerGui.")
	return localPlayer:WaitForChild("PlayerGui")
end

local guiParent = getGuiParent()
local old = guiParent:FindFirstChild("LilyClient")
if old then
	old:Destroy()
end

-- ============ TARGETING ============
local function isAlive(model)
	local hum = model:FindFirstChildOfClass("Humanoid")
	return hum ~= nil and hum.Health > 0
end

local function sameTeam(plr)
	return CONFIG.TeamCheck
		and plr.Team ~= nil
		and localPlayer.Team ~= nil
		and plr.Team == localPlayer.Team
end

local function collectCandidates()
	local list = {}
	local seen = {}
	local myChar = localPlayer.Character

	for _, inst in ipairs(CollectionService:GetTagged(CONFIG.TargetTag)) do
		if inst:IsA("Model") and inst ~= myChar and not seen[inst] then
			seen[inst] = true
			table.insert(list, inst)
		end
	end

	if CONFIG.IncludePlayers then
		for _, plr in ipairs(Players:GetPlayers()) do
			local char = plr.Character
			if plr ~= localPlayer and char and not seen[char] and not sameTeam(plr) then
				seen[char] = true
				table.insert(list, char)
			end
		end
	end

	return list
end

-- Returns the best part and its offset (pixels) from the crosshair, or nil.
local function findBestTarget(camera)
	local crosshair = UserInputService:GetMouseLocation()
	local origin = camera.CFrame.Position
	local bestPart, bestOffset, bestDist = nil, nil, math.huge

	for _, model in ipairs(collectCandidates()) do
		if isAlive(model) then
			local part = model:FindFirstChild(settings.TargetPart)
			if part and part:IsA("BasePart") and (part.Position - origin).Magnitude <= CONFIG.MaxDistance then
				local screenPos, onScreen = camera:WorldToViewportPoint(part.Position)
				if onScreen and screenPos.Z > 0 then
					local offset = Vector2.new(screenPos.X, screenPos.Y) - crosshair
					local d = offset.Magnitude
					if d <= settings.FOV and d < bestDist then
						bestDist = d
						bestPart = part
						bestOffset = offset
					end
				end
			end
		end
	end

	return bestPart, bestOffset
end

-- ============ AIM LOOP ============
local function isActive()
	if not settings.Enabled then
		return false
	end
	if settings.Activation == "Right Mouse" then
		return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
	end
	return toggleState
end

local function smoothFactor()
	if settings.Smoothness <= 0 then
		return 1
	end
	return math.clamp(1 / settings.Smoothness, 0, 1)
end

local function onRenderStep()
	if destroyed then
		return
	end
	local camera = Workspace.CurrentCamera
	if not camera or not isActive() then
		currentTarget = nil
		return
	end

	local part, offset = findBestTarget(camera)
	currentTarget = part
	if not part then
		return
	end

	if HAS_MOUSE_MOVE and CONFIG.UseMouseMove then
		-- Move the mouse toward the target; the game's own camera and viewmodel follow input normally.
		local a = smoothFactor()
		mousemoverel(offset.X * a, offset.Y * a)
	else
		-- Fallback: write the camera. This can conflict with the viewmodel.
		local current = camera.CFrame
		local goal = CFrame.lookAt(current.Position, part.Position)
		camera.CFrame = current:Lerp(goal, smoothFactor())
	end
end

-- Lowest-priority-value-last: runs after the game's camera update.
RunService:UnbindFromRenderStep(CONFIG.BindName)
RunService:BindToRenderStep(CONFIG.BindName, Enum.RenderPriority.Last.Value, onRenderStep)

-- ============ RESPAWN ============
track(localPlayer.CharacterAdded:Connect(function()
	currentTarget = nil
	toggleState = false
end))

-- ============ UI ============
local purple = Color3.fromRGB(151, 91, 255)
local background = Color3.fromRGB(17, 16, 24)
local panel = Color3.fromRGB(28, 26, 38)
local white = Color3.fromRGB(240, 237, 250)
local muted = Color3.fromRGB(145, 140, 160)

local gui = Instance.new("ScreenGui")
gui.Name = "LilyClient"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = guiParent

local function label(parent, text, position, size, fontSize, color)
	local obj = Instance.new("TextLabel")
	obj.BackgroundTransparency = 1
	obj.Position = position
	obj.Size = size
	obj.Font = Enum.Font.GothamSemibold
	obj.Text = text
	obj.TextSize = fontSize
	obj.TextColor3 = color or white
	obj.TextXAlignment = Enum.TextXAlignment.Left
	obj.Parent = parent
	return obj
end

local function button(parent, text, position, size)
	local obj = Instance.new("TextButton")
	obj.Position = position
	obj.Size = size
	obj.BackgroundColor3 = panel
	obj.Text = text
	obj.TextColor3 = white
	obj.Font = Enum.Font.GothamSemibold
	obj.TextSize = 12
	obj.AutoButtonColor = true
	obj.Parent = parent
	Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 7)
	return obj
end

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(390, 405)
main.Position = UDim2.new(0.5, -195, 0.5, -202)
main.BackgroundColor3 = background
main.BorderSizePixel = 0
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local outline = Instance.new("UIStroke", main)
outline.Color = purple
outline.Thickness = 1.4

-- Header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 65)
header.BackgroundColor3 = Color3.fromRGB(23, 21, 33)
header.BorderSizePixel = 0
header.Parent = main
Instance.new("UICorner", header).CornerRadius = UDim.new(0, 12)

label(header, "LILY", UDim2.fromOffset(18, 8), UDim2.fromOffset(130, 28), 21, purple)
label(header, "CLIENT CONFIGURATION", UDim2.fromOffset(19, 35), UDim2.fromOffset(200, 16), 9, muted)
local status = label(header, "● READY", UDim2.new(1, -150, 0, 24), UDim2.fromOffset(130, 18), 10, Color3.fromRGB(100, 220, 150))

-- Aim enable
label(main, "AIM CONFIGURATION", UDim2.fromOffset(18, 80), UDim2.fromOffset(250, 20), 11, muted)
local enabledButton = button(main, "AIM ASSIST: OFF", UDim2.fromOffset(18, 108), UDim2.new(1, -36, 0, 38))

local function refreshEnabled()
	enabledButton.Text = settings.Enabled and "AIM ASSIST: ON" or "AIM ASSIST: OFF"
	enabledButton.BackgroundColor3 = settings.Enabled and Color3.fromRGB(75, 43, 120) or panel
end

-- FOV
label(main, "FIELD OF VIEW", UDim2.fromOffset(18, 158), UDim2.fromOffset(180, 20), 11, muted)
local fovValue = label(main, tostring(settings.FOV), UDim2.new(1, -65, 0, 158), UDim2.fromOffset(45, 20), 12, purple)
local fovMinus = button(main, "-", UDim2.fromOffset(18, 185), UDim2.fromOffset(42, 30))
local fovPlus = button(main, "+", UDim2.fromOffset(330, 185), UDim2.fromOffset(42, 30))
local fovTrack = Instance.new("Frame")
fovTrack.Position = UDim2.fromOffset(70, 197)
fovTrack.Size = UDim2.fromOffset(250, 5)
fovTrack.BackgroundColor3 = panel
fovTrack.BorderSizePixel = 0
fovTrack.Parent = main
local fovFill = Instance.new("Frame")
fovFill.BackgroundColor3 = purple
fovFill.BorderSizePixel = 0
fovFill.Parent = fovTrack

local function updateFOV(value)
	settings.FOV = math.clamp(value, 0, 400)
	fovValue.Text = tostring(settings.FOV)
	fovFill.Size = UDim2.new(settings.FOV / 400, 0, 1, 0)
end

-- Smoothness
label(main, "SMOOTHNESS", UDim2.fromOffset(18, 230), UDim2.fromOffset(180, 20), 11, muted)
local smoothValue = label(main, tostring(settings.Smoothness), UDim2.new(1, -65, 0, 230), UDim2.fromOffset(45, 20), 12, purple)
local smoothMinus = button(main, "-", UDim2.fromOffset(18, 257), UDim2.fromOffset(42, 30))
local smoothPlus = button(main, "+", UDim2.fromOffset(330, 257), UDim2.fromOffset(42, 30))
local smoothTrack = Instance.new("Frame")
smoothTrack.Position = UDim2.fromOffset(70, 269)
smoothTrack.Size = UDim2.fromOffset(250, 5)
smoothTrack.BackgroundColor3 = panel
smoothTrack.BorderSizePixel = 0
smoothTrack.Parent = main
local smoothFill = Instance.new("Frame")
smoothFill.BackgroundColor3 = purple
smoothFill.BorderSizePixel = 0
smoothFill.Parent = smoothTrack

local function updateSmooth(value)
	settings.Smoothness = math.clamp(value, 0, 20)
	smoothValue.Text = tostring(settings.Smoothness)
	smoothFill.Size = UDim2.new(settings.Smoothness / 20, 0, 1, 0)
end

-- Target part
label(main, "TARGET PART", UDim2.fromOffset(18, 302), UDim2.fromOffset(120, 20), 11, muted)
local partButton = button(main, settings.TargetPart, UDim2.new(1, -155, 0, 296), UDim2.fromOffset(137, 32))

-- Activation
label(main, "ACTIVATION", UDim2.fromOffset(18, 343), UDim2.fromOffset(120, 20), 11, muted)
local activationButton = button(main, settings.Activation, UDim2.new(1, -155, 0, 337), UDim2.fromOffset(137, 32))

-- Footer
label(main, "RIGHT CTRL = UI   END = UNLOAD", UDim2.fromOffset(18, 379), UDim2.fromOffset(300, 16), 9, muted)

-- ============ CLEANUP ============
cleanup = function()
	if destroyed then
		return
	end
	destroyed = true
	pcall(function()
		RunService:UnbindFromRenderStep(CONFIG.BindName)
	end)
	for _, conn in ipairs(connections) do
		conn:Disconnect()
	end
	table.clear(connections)
	local g = guiParent:FindFirstChild("LilyClient")
	if g then
		g:Destroy()
	end
	if ENV.LilyUnload == cleanup then
		ENV.LilyUnload = nil
	end
end

ENV.LilyUnload = cleanup

-- Only hook Destroying when `script` exists (it is nil under most executors).
local hostScript = typeof(script) == "Instance" and script or nil
if hostScript then
	track(hostScript.Destroying:Connect(cleanup))
end

-- ============ BUTTON HANDLERS ============
track(enabledButton.MouseButton1Click:Connect(function()
	settings.Enabled = not settings.Enabled
	refreshEnabled()
end))

track(fovMinus.MouseButton1Click:Connect(function() updateFOV(settings.FOV - 10) end))
track(fovPlus.MouseButton1Click:Connect(function() updateFOV(settings.FOV + 10) end))
track(smoothMinus.MouseButton1Click:Connect(function() updateSmooth(settings.Smoothness - 1) end))
track(smoothPlus.MouseButton1Click:Connect(function() updateSmooth(settings.Smoothness + 1) end))

track(partButton.MouseButton1Click:Connect(function()
	settings.TargetPart = settings.TargetPart == "Head" and "UpperTorso" or "Head"
	partButton.Text = settings.TargetPart
end))

track(activationButton.MouseButton1Click:Connect(function()
	settings.Activation = settings.Activation == "Right Mouse" and "Toggle" or "Right Mouse"
	toggleState = false
	activationButton.Text = settings.Activation
end))

-- Status line
track(RunService.Heartbeat:Connect(function()
	if destroyed then
		return
	end
	if not settings.Enabled then
		status.Text = "● OFF"
		status.TextColor3 = muted
	elseif currentTarget then
		status.Text = "● LOCKED"
		status.TextColor3 = Color3.fromRGB(100, 220, 150)
	else
		status.Text = "● READY"
		status.TextColor3 = Color3.fromRGB(200, 200, 120)
	end
end))

-- Dragging
local dragging = false
local dragStart
local startPosition

track(header.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPosition = main.Position
	end
end))

track(UserInputService.InputChanged:Connect(function(input)
	if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
		local delta = input.Position - dragStart
		main.Position = UDim2.new(
			startPosition.X.Scale, startPosition.X.Offset + delta.X,
			startPosition.Y.Scale, startPosition.Y.Offset + delta.Y
		)
	end
end))

track(UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end))

-- Keys: UI toggle, toggle-mode aim key, unload
track(UserInputService.InputBegan:Connect(function(input, processed)
	if processed or destroyed then
		return
	end
	if input.KeyCode == CONFIG.UIToggleKey then
		main.Visible = not main.Visible
	elseif input.KeyCode == CONFIG.ToggleKey and settings.Activation == "Toggle" then
		toggleState = not toggleState
	elseif input.KeyCode == CONFIG.UnloadKey then
		cleanup()
	end
end))

-- Init
updateFOV(settings.FOV)
updateSmooth(settings.Smoothness)
refreshEnabled()

print(string.format("[LILY] Loaded. Aim method: %s. Right Ctrl = UI, End = unload.",
	(HAS_MOUSE_MOVE and CONFIG.UseMouseMove) and "mousemoverel" or "camera"))
