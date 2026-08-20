- leak by discord.gg/TBBAUZu8cW lowkey he is the best
repeat task.wait() until game:IsLoaded()
local Players, RunService, UIS, TweenService, Lighting, HttpService = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService"), game:GetService("Lighting"), game:GetService("HttpService")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")

local isfile = isfile or function() return false end
local readfile = readfile or function() return nil end
local writefile = writefile or function() end
local getconnections = getconnections or get_signal_cons or getconnects or function() return {} end

local tpBatEnabled = false
local tpBatConn = nil
local setTpBatVisual = nil

local BatList = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}
local HittingCooldown = false

local function getBat()
    local character = LocalPlayer.Character
    if not character then return nil end
    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
    for _, name in ipairs(BatList) do
        local tool = character:FindFirstChild(name) or (backpack and backpack:FindFirstChild(name))
        if tool then return tool end
    end
    for _, child in ipairs(character:GetChildren()) do
        if child:IsA("Tool") and child.Name:lower():find("bat") then return child end
    end
    if backpack then
        for _, child in ipairs(backpack:GetChildren()) do
            if child:IsA("Tool") and child.Name:lower():find("bat") then return child end
        end
    end
    return nil
end

local function getClosestPlayer()
    local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    local closest, minDist = nil, math.huge
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local targetRoot = player.Character:FindFirstChild("HumanoidRootPart")
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
            if targetRoot and humanoid and humanoid.Health > 0 then
                local distance = (targetRoot.Position - root.Position).Magnitude
                if distance < minDist then minDist = distance; closest = targetRoot end
            end
        end
    end
    return closest
end

local function tryHitBat()
    if HittingCooldown then return end
    local character = LocalPlayer.Character
    if not character then return end
    local bat = getBat()
    if not bat then return end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if bat.Parent ~= character and humanoid then
        pcall(function() humanoid:EquipTool(bat) end)
        task.wait(0.05)
    end
    local remote = bat:FindFirstChildOfClass("RemoteEvent")
    if remote and remote:IsA("RemoteEvent") then
        pcall(function() remote:FireServer() end)
    else
        pcall(function() bat:Activate() end)
    end
end

local function startTpBat()
    if tpBatConn then task.cancel(tpBatConn); tpBatConn = nil end
    tpBatConn = task.spawn(function()
        while tpBatEnabled do
            task.wait(0.05)
            pcall(function()
                local target = getClosestPlayer()
                if not target then return end
                local character = LocalPlayer.Character
                if not character then return end
                local hrp = character:FindFirstChild("HumanoidRootPart")
                if not hrp then return end
                local distance = (target.Position - hrp.Position).Magnitude
                if distance > 8 then
                    hrp.CFrame = CFrame.new(target.Position + Vector3.new(0, 2, 0)) * CFrame.Angles(0, math.random() * math.pi * 2, 0)
                    hrp.AssemblyLinearVelocity = Vector3.zero
                end
                tryHitBat()
            end)
        end
    end)
end

local function stopTpBat()
    tpBatEnabled = false
    if tpBatConn then task.cancel(tpBatConn); tpBatConn = nil end
end

local cursedInstaReset
do
    local cursedResetRemote = nil
    local RESET_GUID = "f888ee6e-c86d-46e1-93d7-0639d6635d42"
    local function findCursedResetRemote()
        if cursedResetRemote then return cursedResetRemote end
        for _, descendant in ipairs(game:GetDescendants()) do
            if descendant:IsA("RemoteEvent") and descendant.Name:sub(1, 3) == "RE/" then
                cursedResetRemote = descendant
                return cursedResetRemote
            end
        end
        return nil
    end

    cursedInstaReset = function()
        local remote = findCursedResetRemote()
        if not remote then return end
        local character = LocalPlayer.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid.Health <= 0 then
            pcall(function() remote:FireServer(RESET_GUID, LocalPlayer, "balloon") end)
            return
        end
        local resetDetected = false
        local connections = {}
        if humanoid then
            table.insert(connections, humanoid.Died:Connect(function() resetDetected = true end))
            table.insert(connections, humanoid:GetPropertyChangedSignal("Health"):Connect(function()
                if humanoid.Health <= 0 then resetDetected = true end
            end))
        end
        if character then
            table.insert(connections, character.AncestryChanged:Connect(function(_, parent)
                if not parent then resetDetected = true end
            end))
        end
        task.spawn(function()
            for _ = 1, 50 do
                if resetDetected then break end
                pcall(function() remote:FireServer(RESET_GUID, LocalPlayer, "balloon") end)
                task.wait()
            end
            for _, conn in ipairs(connections) do
                pcall(function() conn:Disconnect() end)
            end
        end)
    end
    task.spawn(function()
        task.wait(2)
        if cursedResetRemote then return end
        findCursedResetRemote()
    end)
    pcall(function()
        if hookfunction and newcclosure then
            local oldFire
            oldFire = hookfunction(Instance.new("RemoteEvent").FireServer, newcclosure(function(self, ...)
                if not cursedResetRemote and typeof(self) == "Instance" and self:IsA("RemoteEvent") and self.Name:sub(1, 3) == "RE/" then
                    cursedResetRemote = self
                end
                return oldFire(self, ...)
            end))
        end
    end)
end

local State = {
    normalSpeed = 59, carrySpeed = 29, laggerSpeed = 10.1, laggerCarrySpeed = 29,
    laggerCarryEnabled = false, speedToggled = false, laggerEnabled = false,
    infJumpEnabled = false, antiRagdollEnabled = false, fpsBoostEnabled = false,
    guiVisible = true, uiLocked = false, isStealing = false,
    lastStealTick = 0, autoLeftEnabled = false, autoRightEnabled = false,
    medusaLastUsed = 0, medusaDebounce = false, medusaCounterEnabled = false,
    medusaResetEnabled = false, batAimbotToggled = false, autoSwingEnabled = false,
    batCounterEnabled = false, batCounterDebounce = false,
    batV2Toggled = false, batV2HittingCooldown = false, dropEnabled = false,
    _tpInProgress = false, lastMoveDir = Vector3.new(0, 0, 0), unwalkEnabled = false,
    _prevCarry = 29, _prevSpeed = false, antiBatEnabled = false,
    autoTpJumpDebounce = false, autoTpJumpCount = 0, stretchRezEnabled = false,
    roseModeEnabled = false, aimbotSpeed = 59, batV2Speed = 59, autoPlaySpeed = 59,
    buttonsLocked = false, buttonPositions = {}, autoTpEnabled = false,
    autoTpHeight = 20, hideButtons = false
}

local Keys = {
    speed = Enum.KeyCode.Q, guiHide = Enum.KeyCode.LeftControl,
    autoLeft = Enum.KeyCode.L, autoRight = Enum.KeyCode.R,
    lagger = Enum.KeyCode.Unknown, tpDown = Enum.KeyCode.Unknown,
    drop = Enum.KeyCode.H, aimbot = Enum.KeyCode.Unknown,
    batV2 = Enum.KeyCode.Unknown, tpBat = Enum.KeyCode.Unknown,
    reset = Enum.KeyCode.T, autoTP = Enum.KeyCode.Unknown
}

local Steal = { AutoStealEnabled = false, StealRadius = 20, StealDuration = 0.25 }
local CONFIG_FILE = "MachoHubConfig.json"
local MOVE_KEYS = {[Enum.KeyCode.W]=true,[Enum.KeyCode.A]=true,[Enum.KeyCode.S]=true,[Enum.KeyCode.D]=true,[Enum.KeyCode.Up]=true,[Enum.KeyCode.Left]=true,[Enum.KeyCode.Down]=true,[Enum.KeyCode.Right]=true}
local Conns = { autoSteal = nil, antiRag = nil, aimbot = nil, batV2Aimbot = nil, anchor = {}, batCounter = nil, unwalk = nil, tpBat = nil }

local h, hrp, miniToggleBtn, pbFrame, progressFill, stealLbl, progressPct, progressRadLbl, candyContainer, lockBtn, animStatusLbl, applyPack
local setInfJump, setAntiRag, setFps, setMedusaCounter, setMedusaReset, setUnwalkToggle, setAutoSwing, setInstaGrab, setBatCounter, setStretchRez, setRoseMode, setLockBtns, setAutoTp, setHideButtons
local setupMedusaCounter, stopMedusaCounter, startAntiRagdoll, stopAntiRagdoll, applyFPSBoost, startAutoSteal, stopAutoSteal, startAutoLeft, stopAutoLeft, startAutoRight, stopAutoRight, startBatAimbot, stopBatAimbot, startBatCounter, stopBatCounter, startBatV2Aimbot, stopBatV2Aimbot, runDropBrainrot, stopDropBrainrot, startUnwalk, stopUnwalk, saveConfig, loadConfig, doTpDownRaycast

local keybindBtnRefs = {}
local candyBtnRefs = {}
local toggleStateSetters = {}
local normalBox, carryBox, laggerBox, laggerCarryBox, aimbotSpeedBox, batV2SpeedBox, autoPlaySpeedBox, autoTpHeightBox
local uiScaleObj
local _mvDrag, _mvInput, _mvStart, _mvStartPos, _mvMoved = false, nil, nil, nil, false

local _lastTPDownTime = 0
local function doTpDownRaycast(force)
    pcall(function()
        local character = LocalPlayer.Character
        if not character then return end
        local root = character:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid or humanoid.Health <= 0 then return end
        local now = tick()
        if now - _lastTPDownTime < 0.08 then return end
        _lastTPDownTime = now
        local raycastParams = RaycastParams.new()
        raycastParams.FilterDescendantsInstances = {character}
        raycastParams.FilterType = Enum.RaycastFilterType.Exclude
        local result = Workspace:Raycast(root.Position, Vector3.new(0, -500, 0), raycastParams)
        local targetY = result and (result.Position.Y + (humanoid.HipHeight or 2) + (root.Size.Y / 2) + 0.1) or -7.00
        local _, yaw, _ = root.CFrame:ToEulerAnglesYXZ()
        root.CFrame = CFrame.new(root.Position.X, targetY, root.Position.Z) * CFrame.Angles(0, yaw, 0)
        root.Velocity = Vector3.zero
    end)
end

local autoTpJumpConn
local function startAutoTp()
    if autoTpJumpConn then autoTpJumpConn:Disconnect() end
    State.autoTpJumpCount = 0
    autoTpJumpConn = UIS.JumpRequest:Connect(function()
        if not State.autoTpEnabled then return end
        State.autoTpJumpCount = State.autoTpJumpCount + 1
        if State.autoTpJumpCount >= 4 then
            State.autoTpJumpCount = 0
            if State.autoTpJumpDebounce then return end
            State.autoTpJumpDebounce = true
            doTpDownRaycast(true)
            task.wait(0.2)
            State.autoTpJumpDebounce = false
        end
    end)
end

local function stopAutoTp()
    if autoTpJumpConn then autoTpJumpConn:Disconnect(); autoTpJumpConn = nil end
    State.autoTpJumpDebounce = false
    State.autoTpJumpCount = 0
end

local GAMEPAD_KEYS = { [Enum.KeyCode.ButtonA]=true, [Enum.KeyCode.ButtonB]=true, [Enum.KeyCode.ButtonX]=true, [Enum.KeyCode.ButtonY]=true, [Enum.KeyCode.ButtonL1]=true, [Enum.KeyCode.ButtonR1]=true, [Enum.KeyCode.ButtonL2]=true, [Enum.KeyCode.ButtonR2]=true, [Enum.KeyCode.ButtonL3]=true, [Enum.KeyCode.ButtonR3]=true, [Enum.KeyCode.ButtonStart]=true, [Enum.KeyCode.ButtonSelect]=true, [Enum.KeyCode.DPadUp]=true, [Enum.KeyCode.DPadDown]=true, [Enum.KeyCode.DPadLeft]=true, [Enum.KeyCode.DPadRight]=true }
local function isGamepadInput(input) return input and input.UserInputType and input.UserInputType.Name:match("^Gamepad") ~= nil end
local function isBindableInput(input) if not input or input.KeyCode == Enum.KeyCode.Unknown then return false end; if input.UserInputType == Enum.UserInputType.Keyboard then return true end; return isGamepadInput(input) and GAMEPAD_KEYS[input.KeyCode] == true end
local function getKeyLabel(key, isGamepad) return isGamepad and "ðŸŽ®" .. key.Name:sub(1, 6) or key.Name:sub(1, 7) end

local PACKS = { ["Adidas Sports"] = { WalkAnim = 18537392113, RunAnim = 18537384940, JumpAnim = 18537380791, FallAnim = 18537367238, SwimIdle = 18537387180, Swim = 18537389531, Animation1 = 18537376492, Animation2 = 18537371272, ClimbAnim = 18537363391 }, ["Normal"] = { Walk = 507777826, Run = 507767714, Jump = 507765000, Fall = 507767968, Climb = 507765644, Swim = 507784897, Idle = {507766388, 507766666} } }
local currentPackName = "None"
local function applyPack(packName)
    local pack = PACKS[packName]
    if not pack then return false end
    local char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    local animate = char:FindFirstChild("Animate")
    if not animate then return false end
    local humanoid = char:FindFirstChildOfClass("Humanoid")
    for _, track in ipairs(humanoid:GetPlayingAnimationTracks()) do pcall(function() track:Stop(0) end) end
    animate.Disabled = true
    task.wait(0.06)
    animate.Disabled = false
    currentPackName = packName
    return true
end

startAntiRagdoll = function()
    if Conns.antiRag then return end
    Conns.antiRag = RunService.Heartbeat:Connect(function()
        if not State.antiRagdollEnabled then return end
        local character = LocalPlayer.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        local root = character:FindFirstChild("HumanoidRootPart")
        if not (humanoid and root) then return end
        local state = humanoid:GetState()
        local ragdolled = (state == Enum.HumanoidStateType.Physics or state == Enum.HumanoidStateType.Ragdoll or state == Enum.HumanoidStateType.FallingDown)
        local endTime = LocalPlayer:GetAttribute("RagdollEndTime")
        if endTime and (endTime - Workspace:GetServerTimeNow()) > 0 then ragdolled = true end
        if ragdolled then
            pcall(function() LocalPlayer:SetAttribute("RagdollEndTime", Workspace:GetServerTimeNow()) end)
            for _, d in ipairs(character:GetDescendants()) do if d:IsA("BallSocketConstraint") or (d:IsA("Attachment") and d.Name:find("RagdollAttachment")) then d:Destroy() end end
            for _, obj in ipairs(character:GetDescendants()) do if obj:IsA("Motor6D") and obj.Enabled == false then obj.Enabled = true end end
            if humanoid.Health > 0 then humanoid:ChangeState(Enum.HumanoidStateType.Running) end
            Workspace.CurrentCamera.CameraSubject = humanoid
            root.Anchored = false
        end
    end)
end

stopAntiRagdoll = function() if Conns.antiRag then Conns.antiRag:Disconnect(); Conns.antiRag = nil end end
applyFPSBoost = function() pcall(function() setfpscap(999) end); Workspace.DescendantAdded:Connect(function(v) if v:IsA("BasePart") then v.CastShadow = false end end) end

local gui = Instance.new("ScreenGui", game:GetService("CoreGui") or LocalPlayer:WaitForChild("PlayerGui"))
gui.Name = "MachoHUB"
gui.ResetOnSpawn = false

local mainOuter = Instance.new("Frame", gui)
mainOuter.Size = UDim2.new(0, 420, 0, 470)
mainOuter.BackgroundColor3 = Color3.fromRGB(13, 13, 16)
mainOuter.Position = UDim2.new(0, 20, 0, 2)
Instance.new("UICorner", mainOuter).CornerRadius = UDim.new(0, 30)

miniToggleBtn = Instance.new("TextButton", gui)
miniToggleBtn.Size = UDim2.new(0, 140, 0, 45)
miniToggleBtn.Position = UDim2.new(0.5, -70, 0, 75)
miniToggleBtn.BackgroundColor3 = Color3.fromRGB(13, 13, 16)
miniToggleBtn.Text = "MACHOHUB"
miniToggleBtn.TextColor3 = Color3.new(1, 1, 1)
miniToggleBtn.MouseButton1Click:Connect(function() mainOuter.Visible = not mainOuter.Visible end)
Instance.new("UICorner", miniToggleBtn).CornerRadius = UDim.new(1, 0)

saveConfig = function()
    local config = { speed = State.normalSpeed, infJump = State.infJumpEnabled }
    pcall(function() writefile(CONFIG_FILE, HttpService:JSONEncode(config)) end)
end

loadConfig = function()
    if isfile(CONFIG_FILE) then
        local data = HttpService:JSONDecode(readfile(CONFIG_FILE))
        State.normalSpeed = data.speed or 59
        State.infJumpEnabled = data.infJump or false
    end
end

UIS.JumpRequest:Connect(function()
    if State.infJumpEnabled then
        local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if hrp then hrp.Velocity = Vector3.new(hrp.Velocity.X, 55, hrp.Velocity.Z) end
    end
end)

task.defer(loadConfig)

local watermark = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
local wl = Instance.new("TextLabel", watermark)
wl.Text = "discord.gg/irish"
wl.Size = UDim2.new(0, 200, 0, 50)
wl.Position = UDim2.new(0, 10, 0, 10)
wl.TextColor3 = Color3.new(1, 1, 1)
wl.BackgroundTransparency = 1
