-- Wang Script v7.3 LITE (60FPS / iPhone 13) | TPS Street Soccer
-- Auto: 60 FPS cap, network flags, FPS boost. No extra options.

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Lighting         = game:GetService("Lighting")
local Workspace        = game:GetService("Workspace")

local lplr = Players.LocalPlayer

if _G.WangScriptCleanup then pcall(_G.WangScriptCleanup) end

local masterConnections = {}
local function trackConn(conn)
    if conn then table.insert(masterConnections, conn) end
    return conn
end

-- ============================================================
-- AUTO PERFORMANCE (iPhone 13 / 60Hz tuned, runs instantly)
-- ============================================================
if setfpscap then pcall(function() setfpscap(60) end) end          -- iPhone 13 = 60Hz screen
pcall(function() settings().Physics.AllowSleep = false end)
pcall(function() settings().Physics.PhysicsEnvironmentalThrottle = Enum.EnviromentalPhysicsThrottle.Disabled end)
if sethiddenproperty then
    pcall(function() sethiddenproperty(lplr, "MaximumSimulationRadius", math.huge) end)
    pcall(function() sethiddenproperty(lplr, "SimulationRadius", math.huge) end)
end
if setfflag then
    pcall(function() setfflag("S2PhysicsSenderRate", "250") end)
    pcall(function() setfflag("DFIntS2PhysicsSenderRate", "250") end)
end
-- FPS boost (lighting + particles) auto-on
local savedGlobalShadows = Lighting.GlobalShadows
Lighting.GlobalShadows = false
local savedFog = Lighting.FogEnd
Lighting.FogEnd = 100000
task.spawn(function()
    for _, v in ipairs(Workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") or v:IsA("Smoke") or v:IsA("Fire") or v:IsA("Sparkles")
            or v:IsA("PointLight") or v:IsA("SurfaceLight") or v:IsA("SpotLight") then
            v.Enabled = false
        elseif v:IsA("BasePart") then
            v.CastShadow = false
        end
        task.wait() -- chunked, no hitch
    end
end)

local pgui = lplr:FindFirstChildOfClass("PlayerGui") or lplr:WaitForChild("PlayerGui", 10)
if not pgui then pgui = lplr:WaitForChild("PlayerGui") end

-- ============================================================
-- CACHED REFERENCES & STATE
-- ============================================================
local cachedChar, cachedHum, cachedRoot, cachedHead, cachedAnimator = nil, nil, nil, nil, nil
local cachedMainLeg, cachedOffLeg = nil, nil
local cachedTPS = nil
local lastPrefFootVal = nil
local clock = os.clock

local function updateLegCache()
    if not (cachedChar and cachedHum) then cachedMainLeg, cachedOffLeg = nil, nil; return end
    local pf    = Lighting:FindFirstChild(lplr.Name)
    local pfoot = pf and pf:FindFirstChild("PreferredFoot")
    local fVal  = pfoot and pfoot.Value or 1
    lastPrefFootVal = fVal
    local right = (fVal == 1)
    if cachedHum.RigType == Enum.HumanoidRigType.R6 then
        cachedMainLeg = cachedChar:FindFirstChild(right and "Right Leg" or "Left Leg") or cachedChar:FindFirstChild("Right Leg")
        cachedOffLeg  = cachedChar:FindFirstChild(right and "Left Leg" or "Right Leg") or cachedChar:FindFirstChild("Left Leg")
    else
        cachedMainLeg = cachedChar:FindFirstChild(right and "RightLowerLeg" or "LeftLowerLeg") or cachedChar:FindFirstChild("RightLowerLeg")
        cachedOffLeg  = cachedChar:FindFirstChild(right and "LeftLowerLeg" or "RightLowerLeg") or cachedChar:FindFirstChild("LeftLowerLeg")
    end
end

local function refreshCharacterCache(char)
    cachedChar = char
    if not char then
        cachedHum, cachedRoot, cachedHead, cachedAnimator, cachedMainLeg, cachedOffLeg = nil, nil, nil, nil, nil, nil
        return
    end
    cachedHum      = char:WaitForChild("Humanoid", 5)
    cachedRoot     = char:WaitForChild("HumanoidRootPart", 5)
    cachedHead     = char:WaitForChild("Head", 5)
    cachedAnimator = cachedHum and (cachedHum:WaitForChild("Animator", 3) or cachedHum) or nil
    updateLegCache()
end

local function GetTPS()
    if cachedTPS and cachedTPS.Parent then return cachedTPS end
    local s = Workspace:FindFirstChild("TPSSystem")
    cachedTPS = s and s:FindFirstChild("TPS") or nil
    return cachedTPS
end

-- ============================================================
-- TOUCH ENGINE
-- ============================================================
local TOUCH_COOLDOWN = 0.02
local lastMainTouch, lastOffTouch = 0, 0
local lastTouch_at = 0

local function safeTouch(limb, target)
    if not (limb and target and limb.Parent and target.Parent) then return end
    if firetouchinterest then
        lastTouch_at = clock()
        pcall(function()
            firetouchinterest(limb, target, 0)
            firetouchinterest(limb, target, 1)
        end)
    end
end

local function isOwnSynthetic()
    return (clock() - lastTouch_at) < 0.02
end

local function touchBothLegs(target)
    local pf = Lighting:FindFirstChild(lplr.Name)
    local pfoot = pf and pf:FindFirstChild("PreferredFoot")
    if (pfoot and pfoot.Value or 1) ~= lastPrefFootVal or not (cachedMainLeg and cachedMainLeg.Parent) then
        updateLegCache()
    end
    if not (cachedMainLeg and cachedMainLeg.Parent) then return end
    local now = clock()
    if (now - lastMainTouch) >= TOUCH_COOLDOWN then
        lastMainTouch = now
        safeTouch(cachedMainLeg, target)
    end
    if cachedOffLeg and cachedOffLeg ~= cachedMainLeg and (now - lastOffTouch) >= TOUCH_COOLDOWN then
        lastOffTouch = now
        safeTouch(cachedOffLeg, target)
    end
end

-- ============================================================
-- TACKLE BLOCKER
-- ============================================================
local tackleEndTime = 0
local activeTrack   = nil
local blockerConn   = nil
local TACKLE_NAMES = {
    "Tackle","TackleL","TackleR",
    "SlideTackle","SlideTackleL","SlideTackleR",
    "OldTackle","OldTackleL","OldTackleR",
    "StandingTackle","StandingTackleL","StandingTackleR",
    "PressureTackle","PressureTackleL"
}

local function hookPassiveTackleBlocker()
    if blockerConn then blockerConn:Disconnect(); blockerConn = nil end
    activeTrack = nil
    if not cachedAnimator then return end
    blockerConn = cachedAnimator.AnimationPlayed:Connect(function(track)
        local tName = track.Name
        local aName = track.Animation and track.Animation.Name or ""
        if table.find(TACKLE_NAMES, tName) or table.find(TACKLE_NAMES, aName) then
            activeTrack = track
            tackleEndTime = clock() + 0.60
            track.Stopped:Once(function()
                -- only the newest tackle may clear the window
                if activeTrack == track then
                    activeTrack = nil
                    tackleEndTime = 0
                end
            end)
        end
    end)
end

local function isTackling()
    return clock() < tackleEndTime
end

-- ============================================================
-- FEATURE STATES
-- ============================================================
local reachOn, headOn = false, false
local touchReactOn, velReactOn = false, false
local reachDist = 5
local airPlatformOn = false
local airForwardForce = 6.0

-- ============================================================
-- MOSS HELPERS
-- ============================================================
local mossBoxes, mossSize = {}, 5
local MOSS_LAYOUT = {
    { CFrame.new(0,  0.2,  0),   1.0, 1.0, 1.0 },
    { CFrame.new(0,  0.1, -0.8), 0.9, 0.8, 0.9 },
    { CFrame.new(0,  0.6,  0),   1.3, 0.6, 1.3 },
    { CFrame.new(0, -0.4,  0),   1.1, 0.6, 1.1 },
}

local function destroyMoss()
    for _, p in ipairs(mossBoxes) do pcall(function() p:Destroy() end) end
    table.clear(mossBoxes)
end

local function updateMossDimensions()
    if not mossSize then return end
    local s = mossSize * 0.55
    for i, layout in ipairs(MOSS_LAYOUT) do
        local p = mossBoxes[i]
        if p and p.Parent then
            p.Size = Vector3.new(s * layout[2], s * layout[3], s * layout[4])
        end
    end
end

local function rebuildHead()
    destroyMoss()
    if not headOn then return end
    local cam = Workspace.CurrentCamera or Workspace
    for _ in ipairs(MOSS_LAYOUT) do
        local p = Instance.new("Part")
        p.Anchored = true; p.CanCollide = false; p.CanTouch = false; p.CanQuery = false; p.Massless = true
        p.Transparency = 1
        p.Color = Color3.fromRGB(255, 105, 180); p.CastShadow = false
        p.Parent = cam
        table.insert(mossBoxes, p)
    end
    updateMossDimensions()
end

local airPlatformPart = nil
local function destroyAirPlatform()
    if airPlatformPart then pcall(function() airPlatformPart:Destroy() end); airPlatformPart = nil end
end

local function rebuildAirPlatform()
    destroyAirPlatform()
    if not airPlatformOn then return end
    airPlatformPart = Instance.new("Part")
    airPlatformPart.Size = Vector3.new(4.0, 0.4, 4.0)
    airPlatformPart.Anchored = true
    airPlatformPart.CanCollide = true
    airPlatformPart.Transparency = 1
    airPlatformPart.CastShadow = false
    airPlatformPart.Parent = Workspace
end

-- ============================================================
-- TOUCH REACT
-- ============================================================
local rcTouchConn, rcTouchAncestryConn = nil, nil
local function hookTouchReact()
    if rcTouchConn then rcTouchConn:Disconnect(); rcTouchConn = nil end
    if rcTouchAncestryConn then rcTouchAncestryConn:Disconnect(); rcTouchAncestryConn = nil end
    if not touchReactOn then return end
    local TPS = GetTPS()
    if not TPS then
        task.delay(0.25, function() if touchReactOn then hookTouchReact() end end)
        return
    end
    rcTouchConn = TPS.Touched:Connect(function(hit)
        if isOwnSynthetic() or isTackling() then return end
        if not (cachedChar and hit and hit.Parent and hit:IsDescendantOf(cachedChar)) then return end
        if hit ~= cachedHead and hit ~= cachedMainLeg and hit ~= cachedOffLeg then return end
        local t = GetTPS()
        if not t then return end
        local maxDist = (hit.Size.Magnitude * 0.5) + (t.Size.X * 0.5) + 1.25
        if (hit.Position - t.Position).Magnitude <= maxDist then
            safeTouch(hit, t)
        end
    end)
    rcTouchAncestryConn = TPS.AncestryChanged:Connect(function()
        cachedTPS = nil
        if touchReactOn then task.delay(0.25, hookTouchReact) end
    end)
end

-- ============================================================
-- MASTER LOOP
-- ============================================================
local lastReachTick = 0
local lastAirSpamTick = 0
local lastVelTouch = 0
local lastMossRebuild = 0
local lastHeadTouch = 0

local masterSteppedConn = RunService.Stepped:Connect(function()
    if not (cachedChar and cachedRoot and cachedHum and cachedHum.Health > 0) then return end
    local TPS = GetTPS()
    if not TPS then return end

    local rootPos = cachedRoot.Position
    local ballPos = TPS.Position
    if (rootPos - ballPos).Magnitude > 40 then return end
    local tackling = isTackling()
    local now = clock()
    local cam = Workspace.CurrentCamera

    -- 1. REACH (reachDist is now a float, so 1.1 / 1.2 / 12.7 all work)
    if reachOn and not tackling and (now - lastReachTick) >= 0.025 then
        local distRoot = (rootPos - ballPos).Magnitude
        local distLeg  = (cachedMainLeg and cachedMainLeg.Parent) and (cachedMainLeg.Position - ballPos).Magnitude or distRoot
        if math.min(distRoot, distLeg) <= reachDist then
            lastReachTick = now
            touchBothLegs(TPS)
        end
    end

    -- 2. AIR DRIBBLE
    if airPlatformOn and not tackling and airPlatformPart then
        local state = cachedHum:GetState()
        local isAirborne = (state == Enum.HumanoidStateType.Freefall or state == Enum.HumanoidStateType.Jumping)
        local dist = (rootPos - ballPos).Magnitude
        if isAirborne and dist <= 9.0 then
            if cam then
                local camLook = cam.CFrame.LookVector
                local forwardOffset = Vector3.new(camLook.X, 0, camLook.Z).Unit * airForwardForce
                local targetY = math.min(ballPos.Y - 0.65, rootPos.Y - 0.5)
                airPlatformPart.CFrame = CFrame.new(rootPos.X + (forwardOffset.X * 0.2), targetY, rootPos.Z + (forwardOffset.Z * 0.2))
            end
            if (now - lastAirSpamTick) >= 0.01 then
                lastAirSpamTick = now
                touchBothLegs(TPS)
            end
        else
            airPlatformPart.CFrame = CFrame.new(0, -9999, 0)
        end
    end

    -- 3. MOSSING
    if headOn and not tackling and cachedHead and cachedHead.Parent then
        local headCF = cachedHead.CFrame
        local ballRadius = TPS.Size.X * 0.5
        local targetParent = cam or Workspace
        local alive = true
        for i, layout in ipairs(MOSS_LAYOUT) do
            local p = mossBoxes[i]
            if not p or not p.Parent then
                alive = false
            else
                if p.Parent ~= targetParent then p.Parent = targetParent end
                local boxCF = headCF * layout[1]
                p.CFrame = boxCF
                local rel = boxCF:PointToObjectSpace(ballPos)
                local half = (p.Size * 0.5) + Vector3.new(ballRadius, ballRadius, ballRadius)
                if math.abs(rel.X) <= half.X and math.abs(rel.Y) <= half.Y and math.abs(rel.Z) <= half.Z then
                    if (now - lastHeadTouch) >= 0.015 then
                        lastHeadTouch = now
                        safeTouch(cachedHead, TPS)
                    end
                    break
                end
            end
        end
        if not alive and (now - lastMossRebuild) > 1 then
            lastMossRebuild = now
            rebuildHead()
        end
    end

    -- 4. VELOCITY TRAP
    if velReactOn and not tackling and cachedMainLeg and cachedMainLeg.Parent and cachedRoot and cachedRoot.Parent then
        local offset = cachedMainLeg.Position - ballPos
        local dist   = offset.Magnitude
        if dist <= 2.8 and dist >= 0.001 and (now - lastVelTouch) >= 0.03 then
            local relVel = TPS.AssemblyLinearVelocity - cachedRoot.AssemblyLinearVelocity
            if relVel.Magnitude >= 15 and offset.Unit:Dot(relVel.Unit) >= 0.45 then
                lastVelTouch = now
                touchBothLegs(TPS)
            end
        end
    end
end)
trackConn(masterSteppedConn)

-- ============================================================
-- SIMPLE UI (one page, big touch-friendly rows)
-- ============================================================
local BG      = Color3.fromRGB(5,  13, 31)
local ELEM    = Color3.fromRGB(15, 32, 64)
local ACCENT  = Color3.fromRGB(0, 200,255)
local ACCENT2 = Color3.fromRGB(0,  80, 220)
local TXT     = Color3.fromRGB(220,235,255)
local SUB     = Color3.fromRGB(120,150,200)
local CON     = Color3.fromRGB(0,  255,120)
local COFF    = Color3.fromRGB(255, 60, 80)
local WHITE   = Color3.fromRGB(255,255,255)

local function mkCorner(p, r)
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, r or 8); c.Parent = p
end

local function notify(title, desc, good)
    task.spawn(function()
        local gui = Instance.new("ScreenGui")
        gui.IgnoreGuiInset = true; gui.ResetOnSpawn = false; gui.DisplayOrder = 1000; gui.Parent = pgui
        local f = Instance.new("Frame")
        f.Size = UDim2.new(0, 250, 0, 54); f.Position = UDim2.new(0.5, -125, 0, -60)
        f.BackgroundColor3 = ELEM; f.BorderSizePixel = 0; f.Parent = gui; mkCorner(f, 10)
        local s = Instance.new("UIStroke"); s.Color = good ~= false and CON or COFF; s.Thickness = 1.5; s.Parent = f
        local tl = Instance.new("TextLabel"); tl.Size = UDim2.new(1, -24, 0, 22); tl.Position = UDim2.new(0, 12, 0, 4)
        tl.BackgroundTransparency = 1; tl.Text = title; tl.TextSize = 13; tl.Font = Enum.Font.GothamBold
        tl.TextColor3 = TXT; tl.TextXAlignment = Enum.TextXAlignment.Left; tl.Parent = f
        local dl = Instance.new("TextLabel"); dl.Size = UDim2.new(1, -24, 0, 18); dl.Position = UDim2.new(0, 12, 0, 28)
        dl.BackgroundTransparency = 1; dl.Text = desc or ""; dl.TextSize = 11; dl.Font = Enum.Font.Gotham
        dl.TextColor3 = SUB; dl.TextXAlignment = Enum.TextXAlignment.Left; dl.Parent = f
        TweenService:Create(f, TweenInfo.new(0.25, Enum.EasingStyle.Back), {Position = UDim2.new(0.5, -125, 0, 14)}):Play()
        task.delay(2, function()
            if f and f.Parent then
                TweenService:Create(f, TweenInfo.new(0.2), {Position = UDim2.new(0.5, -125, 0, -70)}):Play()
                task.wait(0.25)
            end
            if gui and gui.Parent then gui:Destroy() end
        end)
    end)
end

local old = pgui:FindFirstChild("WangScript")
if old then old:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "WangScript"; ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.IgnoreGuiInset = true; ScreenGui.DisplayOrder = 999
ScreenGui.Parent = pgui

local Win = Instance.new("Frame")
Win.Size = UDim2.new(0, 280, 0, 430); Win.Position = UDim2.new(0, 15, 0, 90)
Win.BackgroundColor3 = BG; Win.BorderSizePixel = 0; Win.Parent = ScreenGui; mkCorner(Win, 12)
local ws = Instance.new("UIStroke"); ws.Color = ACCENT; ws.Thickness = 1.5; ws.Parent = Win

-- drag (title bar only, so the list can scroll)
do
    local drag, dstart, fstart = false, nil, nil
    trackConn(Win.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1 then
            if (inp.Position.Y - Win.AbsolutePosition.Y) > 40 then return end
            drag = true; dstart = inp.Position; fstart = Win.Position
            inp.Changed:Connect(function()
                if inp.UserInputState == Enum.UserInputState.End then drag = false end
            end)
        end
    end))
    trackConn(UserInputService.InputChanged:Connect(function(inp)
        if drag and (inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseMovement) then
            local d = inp.Position - dstart
            Win.Position = UDim2.new(fstart.X.Scale, fstart.X.Offset + d.X, fstart.Y.Scale, fstart.Y.Offset + d.Y)
        end
    end))
end

local TBar = Instance.new("Frame")
TBar.Size = UDim2.new(1, 0, 0, 40); TBar.BackgroundColor3 = ACCENT2; TBar.BorderSizePixel = 0; TBar.Parent = Win; mkCorner(TBar, 12)
local tg = Instance.new("UIGradient")
tg.Color = ColorSequence.new{ColorSequenceKeypoint.new(0, Color3.fromRGB(0,60,200)), ColorSequenceKeypoint.new(1, Color3.fromRGB(0,180,255))}
tg.Rotation = 90; tg.Parent = TBar
local TitleLbl = Instance.new("TextLabel")
TitleLbl.Size = UDim2.new(1, -60, 1, 0); TitleLbl.Position = UDim2.new(0, 12, 0, 0); TitleLbl.BackgroundTransparency = 1
TitleLbl.Text = "⚽ Wang v7.3 Lite"; TitleLbl.TextSize = 14; TitleLbl.Font = Enum.Font.GothamBold
TitleLbl.TextColor3 = WHITE; TitleLbl.TextXAlignment = Enum.TextXAlignment.Left; TitleLbl.Parent = TBar
local HideBtn = Instance.new("TextButton")
HideBtn.Size = UDim2.new(0, 30, 0, 24); HideBtn.Position = UDim2.new(1, -36, 0.5, -12); HideBtn.BackgroundColor3 = Color3.fromRGB(220,40,60)
HideBtn.Text = "—"; HideBtn.TextSize = 14; HideBtn.Font = Enum.Font.GothamBold; HideBtn.TextColor3 = WHITE
HideBtn.BorderSizePixel = 0; HideBtn.Parent = TBar; mkCorner(HideBtn, 6)

local List = Instance.new("ScrollingFrame")
List.Size = UDim2.new(1, 0, 1, -46); List.Position = UDim2.new(0, 0, 0, 46); List.BackgroundTransparency = 1
List.BorderSizePixel = 0; List.ScrollBarThickness = 4; List.ScrollBarImageColor3 = ACCENT
List.ScrollingEnabled = true
List.ScrollingDirection = Enum.ScrollingDirection.Y
List.CanvasSize = UDim2.new(0, 0, 0, 0); List.AutomaticCanvasSize = Enum.AutomaticSize.Y; List.Parent = Win
local lay = Instance.new("UIListLayout"); lay.Padding = UDim.new(0, 6); lay.Parent = List
local pad = Instance.new("UIPadding")
pad.PaddingLeft = UDim.new(0,8); pad.PaddingRight = UDim.new(0,8); pad.PaddingTop = UDim.new(0,8); pad.PaddingBottom = UDim.new(0,8)
pad.Parent = List

local ShowBtn = Instance.new("TextButton")
ShowBtn.Size = UDim2.new(0, 50, 0, 50); ShowBtn.Position = UDim2.new(0, 15, 0.88, 0); ShowBtn.BackgroundColor3 = ACCENT2
ShowBtn.Text = "⚽"; ShowBtn.TextSize = 22; ShowBtn.Font = Enum.Font.GothamBold; ShowBtn.TextColor3 = WHITE
ShowBtn.BorderSizePixel = 0; ShowBtn.Visible = false; ShowBtn.Parent = ScreenGui; mkCorner(ShowBtn, 25)
local ss = Instance.new("UIStroke"); ss.Color = ACCENT; ss.Thickness = 2; ss.Parent = ShowBtn

local sbDrag, sbStart, sbBase, sbMoved = false, nil, nil, false
trackConn(ShowBtn.InputBegan:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1 then
        sbDrag = true; sbMoved = false
        sbStart = inp.Position; sbBase = ShowBtn.Position
    end
end))
trackConn(UserInputService.InputChanged:Connect(function(inp)
    if not sbDrag then return end
    if inp.UserInputType ~= Enum.UserInputType.Touch and inp.UserInputType ~= Enum.UserInputType.MouseMovement then return end
    local d = inp.Position - sbStart
    if math.abs(d.X) > 10 or math.abs(d.Y) > 10 then sbMoved = true end
    ShowBtn.Position = UDim2.new(sbBase.X.Scale, sbBase.X.Offset + d.X, sbBase.Y.Scale, sbBase.Y.Offset + d.Y)
end))
trackConn(UserInputService.InputEnded:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1 then
        sbDrag = false
    end
end))

HideBtn.MouseButton1Click:Connect(function() Win.Visible = false; ShowBtn.Visible = true end)
ShowBtn.MouseButton1Click:Connect(function()
    if sbMoved then sbMoved = false; return end
    Win.Visible = true; ShowBtn.Visible = false
end)

local order = 0
local function mkToggle(title, default, cb)
    order += 1
    local state = default or false
    local f = Instance.new("Frame"); f.Size = UDim2.new(1, 0, 0, 44); f.BackgroundColor3 = ELEM; f.BorderSizePixel = 0; f.LayoutOrder = order; f.Parent = List; mkCorner(f, 8)
    local tl = Instance.new("TextLabel"); tl.Size = UDim2.new(1, -60, 1, 0); tl.Position = UDim2.new(0, 10, 0, 0); tl.BackgroundTransparency = 1
    tl.Text = title; tl.TextSize = 14; tl.Font = Enum.Font.GothamSemibold; tl.TextColor3 = TXT
    tl.TextXAlignment = Enum.TextXAlignment.Left; tl.Parent = f
    local pill = Instance.new("Frame"); pill.Size = UDim2.new(0, 44, 0, 24); pill.Position = UDim2.new(1, -52, 0.5, -12); pill.BackgroundColor3 = state and CON or COFF; pill.BorderSizePixel = 0; pill.Parent = f; mkCorner(pill, 12)
    local knob = Instance.new("Frame"); knob.Size = UDim2.new(0, 18, 0, 18); knob.Position = UDim2.new(0, state and 22 or 4, 0.5, -9); knob.BackgroundColor3 = WHITE; knob.BorderSizePixel = 0; knob.Parent = pill; mkCorner(knob, 9)
    local hit = Instance.new("TextButton"); hit.Size = UDim2.new(1, 0, 1, 0); hit.BackgroundTransparency = 1; hit.Text = ""; hit.Parent = f
    hit.MouseButton1Click:Connect(function()
        state = not state
        TweenService:Create(pill, TweenInfo.new(0.12), {BackgroundColor3 = state and CON or COFF}):Play()
        TweenService:Create(knob, TweenInfo.new(0.12), {Position = UDim2.new(0, state and 22 or 4, 0.5, -9)}):Play()
        cb(state)
    end)
end

-- decimals = null  -> integer steps
-- decimals = n     -> n decimal places, plus a tap-to-nudge value label
local function mkSlider(title, mn, mx, def, step, cb, decimals)
    order += 1
    if not step or step <= 0 then step = 1 end
    if decimals then decimals = math.clamp(math.floor(decimals), 0, 3) end
    local val = def or mn
    val = math.clamp(val, mn, mx)

    local function fmt(v)
        if decimals and decimals > 0 then
            return string.format("%." .. decimals .. "f", v)
        end
        return tostring(math.floor(v + 0.5))
    end
    local function snap(v)
        local snapped = math.floor((v - mn) / step + 0.5) * step + mn
        snapped = math.clamp(snapped, mn, mx)
        if decimals and decimals > 0 then
            -- kill float drift (1.2000000000000002 -> 1.2)
            snapped = tonumber(string.format("%." .. decimals .. "f", snapped)) or snapped
        end
        return math.clamp(snapped, mn, mx)
    end

    local f = Instance.new("Frame"); f.Size = UDim2.new(1, 0, 0, 56); f.BackgroundColor3 = ELEM; f.BorderSizePixel = 0; f.LayoutOrder = order; f.Parent = List; mkCorner(f, 8)
    local tl = Instance.new("TextLabel"); tl.Size = UDim2.new(1, -74, 0, 18); tl.Position = UDim2.new(0, 10, 0, 6); tl.BackgroundTransparency = 1
    tl.Text = title; tl.TextSize = 13; tl.Font = Enum.Font.GothamSemibold; tl.TextColor3 = TXT
    tl.TextXAlignment = Enum.TextXAlignment.Left; tl.Parent = f

    local vl = Instance.new("TextButton"); vl.Size = UDim2.new(0, 62, 0, 20); vl.Position = UDim2.new(1, -70, 0, 5)
    vl.BackgroundColor3 = Color3.fromRGB(8,18,40); vl.BorderSizePixel = 0; vl.AutoButtonColor = false
    vl.Text = fmt(val); vl.TextSize = 13; vl.Font = Enum.Font.GothamBold; vl.TextColor3 = ACCENT
    vl.TextXAlignment = Enum.TextXAlignment.Center; vl.ZIndex = 5; vl.Parent = f; mkCorner(vl, 6)

    local track = Instance.new("Frame"); track.Size = UDim2.new(1, -20, 0, 8); track.Position = UDim2.new(0, 10, 0, 34); track.BackgroundColor3 = Color3.fromRGB(8,18,40); track.BorderSizePixel = 0; track.Parent = f; mkCorner(track, 4)
    local fill = Instance.new("Frame"); fill.Size = UDim2.new((val - mn) / (mx - mn), 0, 1, 0); fill.BackgroundColor3 = ACCENT; fill.BorderSizePixel = 0; fill.Parent = track; mkCorner(fill, 4)
    local knob = Instance.new("Frame"); knob.Size = UDim2.new(0, 18, 0, 18); knob.AnchorPoint = Vector2.new(0.5, 0.5); knob.Position = UDim2.new((val - mn) / (mx - mn), 0, 0.5, 0); knob.BackgroundColor3 = WHITE; knob.BorderSizePixel = 0; knob.ZIndex = 3; knob.Parent = track; mkCorner(knob, 9)

    local function setVal(v)
        val = snap(v)
        local pct = (val - mn) / (mx - mn)
        fill.Size = UDim2.new(pct, 0, 1, 0)
        knob.Position = UDim2.new(pct, 0, 0.5, 0)
        vl.Text = fmt(val)
        cb(val)
    end
    local function upd(ax)
        local width = math.max(track.AbsoluteSize.X, 1)
        local rel = math.clamp((ax - track.AbsolutePosition.X) / width, 0, 1)
        setVal(mn + rel * (mx - mn))
    end

    local hit = Instance.new("TextButton"); hit.Size = UDim2.new(1, 0, 1, 0); hit.BackgroundTransparency = 1; hit.Text = ""
    hit.ZIndex = 2; hit.Parent = f

    local dragging = false
    trackConn(hit.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true; upd(inp.Position.X)
        end
    end))
    trackConn(UserInputService.InputChanged:Connect(function(inp)
        if dragging and (inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseMovement) then upd(inp.Position.X) end
    end))
    trackConn(UserInputService.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.Touch or inp.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end))

    -- tap the number = nudge up one step (wraps to min at max): fine tuning without pixel-hunting
    vl.MouseButton1Click:Connect(function()
        local nextVal = val + step
        if nextVal > mx + (step * 0.001) then nextVal = mn end
        setVal(nextVal)
    end)
end

-- TOGGLES
mkToggle("🦵 Reach", false, function(v) reachOn = v; notify("Reach", v and "ON" or "OFF", v) end)
-- 0.1 steps, one decimal readout: 1.0, 1.1, 1.2 ... 25.0
mkSlider("Reach Distance", 1, 25, 5, 0.1, function(v) reachDist = v end, 1)

mkToggle("⚽ Air Dribble", false, function(v)
    airPlatformOn = v
    if v then rebuildAirPlatform() else destroyAirPlatform() end
    notify("Air Dribble", v and "ON" or "OFF", v)
end)
mkSlider("Forward Nudge Power", 2, 12, 6, 1, function(v) airForwardForce = v end)

mkToggle("🙋 Moss (Headers)", false, function(v)
    headOn = v
    if v then rebuildHead() else destroyMoss() end
    notify("Moss", v and "ON" or "OFF", v)
end)
mkSlider("Moss Size", 1, 12, 5, 1, function(v)
    mossSize = v
    if headOn then updateMossDimensions() end
end)

mkToggle("⚡ Touch React", false, function(v)
    touchReactOn = v; hookTouchReact()
    notify("Touch React", v and "ON" or "OFF", v)
end)

mkToggle("💨 Velocity Trap", false, function(v)
    velReactOn = v
    notify("Vel Trap", v and "ON" or "OFF", v)
end)

-- ============================================================
-- INITIALIZATION & RESPAWN
-- ============================================================
local function onCharacterReady(char)
    refreshCharacterCache(char)
    tackleEndTime = 0
    activeTrack = nil
    hookPassiveTackleBlocker()
    if headOn then rebuildHead() end
    if touchReactOn then hookTouchReact() end
    if airPlatformOn then rebuildAirPlatform() end
end

if lplr.Character then
    task.spawn(onCharacterReady, lplr.Character)
end
trackConn(lplr.CharacterAdded:Connect(onCharacterReady))

-- CLEANUP
_G.WangScriptCleanup = function()
    if rcTouchConn then rcTouchConn:Disconnect(); rcTouchConn = nil end
    if rcTouchAncestryConn then rcTouchAncestryConn:Disconnect(); rcTouchAncestryConn = nil end
    if blockerConn then blockerConn:Disconnect(); blockerConn = nil end
    activeTrack = nil
    destroyMoss()
    destroyAirPlatform()
    Lighting.GlobalShadows = savedGlobalShadows
    Lighting.FogEnd = savedFog
    for _, c in ipairs(masterConnections) do
        if c.Connected then c:Disconnect() end
    end
    if ScreenGui and ScreenGui.Parent then ScreenGui:Destroy() end
end

notify("Wang v7.3 Lite", "Loaded — 60FPS mode ⚡", true)
