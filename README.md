-- MEDVED 超高速連打回収版

local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local Workspace = game:GetService("Workspace")
local VirtualInputManager = game:GetService("VirtualInputManager")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local character = player.Character or player.CharacterAdded:Wait()
local hrp = character:WaitForChild("HumanoidRootPart")

local PLACE_ID = 132273534230449
local running = true
local CENTER = Vector3.new(52.9, -134.8, -142.1)

for _, name in ipairs({"MedvedCrateOnly", "MedvedMonoV2"}) do
    local old = playerGui:FindFirstChild(name)
    if old then old:Destroy() end
end

local screen = Instance.new("ScreenGui")
screen.Name = "MedvedCrateOnly"
screen.ResetOnSpawn = false
screen.IgnoreGuiInset = true
screen.Parent = playerGui

local stopBtn = Instance.new("TextButton")
stopBtn.Size = UDim2.fromOffset(130, 38)
stopBtn.Position = UDim2.new(0.5, -65, 0.10, 0)
stopBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
stopBtn.Text = "停止"
stopBtn.TextColor3 = Color3.new(1, 1, 1)
stopBtn.TextSize = 16
stopBtn.Font = Enum.Font.GothamBold
stopBtn.Parent = screen

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = stopBtn

stopBtn.MouseButton1Click:Connect(function()
    running = false
    print("[SERAPH] 手動停止")
    screen:Destroy()
end)

local function isCratePrompt(prompt)
    if not prompt or not prompt.Enabled then return false end
    local action = (prompt.ActionText or ""):lower()
    local object = (prompt.ObjectText or ""):lower()
    local parentName = (prompt.Parent and prompt.Parent.Name or ""):lower()
    local full = action .. " " .. object .. " " .. parentName

    if action:find("sit") or full:find("sit") or full:find("sofa") or full:find("chair") or full:find("seat") then return false end
    if full:find("door") or full:find("ドア") or full:find("close") or full:find("閉じる") then return false end
    if full:find("shop") or full:find("store") or full:find("button") then return false end

    if full:find("crate") or full:find("chest") or full:find("box") or 
       full:find("loot") or full:find("supply") or full:find("container") or
       full:find("宝箱") or full:find("クレート") or full:find("ボックス") then
        return true
    end
    return false
end

local function getCratePrompts()
    local list = {}
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("ProximityPrompt") and isCratePrompt(v) then
            table.insert(list, v)
        end
    end
    return list
end

local function getDroppedMoney()
    local list = {}
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") or v:IsA("MeshPart") then
            local name = v.Name:lower()
            local parentName = (v.Parent and v.Parent.Name or ""):lower()
            local full = name .. " " .. parentName
            if full:find("shop") or full:find("store") or full:find("gui") or 
               full:find("sign") or full:find("icon") or full:find("button") or
               full:find("sit") or full:find("sofa") or full:find("chair") then
                continue
            end
            if name:find("cash") or name:find("money") or name:find("coin") or 
               name:find("bill") or name:find("note") then
                local prompt = v:FindFirstChildWhichIsA("ProximityPrompt")
                table.insert(list, {part = v, prompt = prompt})
            end
        end
    end
    return list
end

local function getTargetPart(prompt)
    local parent = prompt.Parent
    if not parent then return nil end
    if parent:IsA("Attachment") then parent = parent.Parent end
    if not parent then return nil end
    if parent:IsA("BasePart") then return parent end
    return parent:FindFirstChildWhichIsA("BasePart") or parent:FindFirstChild("Handle") or parent.PrimaryPart
end

-- 超高速連打回収
local function spamCollect(promptOrItem, isMoney)
    if not running then return end

    local targetPart, prompt

    if isMoney then
        local item = promptOrItem
        if not item or not item.part then return end
        targetPart = item.part
        prompt = item.prompt
    else
        prompt = promptOrItem
        if not prompt or not prompt.Parent then return end
        targetPart = getTargetPart(prompt)
        if not targetPart then return end
    end

    -- 一瞬で近づく
    hrp.CFrame = targetPart.CFrame * CFrame.new(0, 2.8, 0)

    -- めちゃくちゃ高速連打
    for i = 1, 18 do
        if not running then break end
        pcall(function()
            if prompt and prompt.Parent and prompt.Enabled then
                fireproximityprompt(prompt)
            end
        end)
        pcall(function()
            VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.E, false, game)
            VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.E, false, game)
        end)
        task.wait(0.025) -- 超短い
    end
end

local function serverHop()
    print("[SERAPH] 中人数サーバー探してホップ...")
    local ok, data = pcall(function()
        return HttpService:JSONDecode(game:HttpGet("https://games.roblox.com/v1/games/" .. PLACE_ID .. "/servers/Public?sortOrder=Asc&limit=100"))
    end)
    if ok and data and data.data then
        local candidates = {}
        for _, server in ipairs(data.data) do
            if server.playing >= 8 and server.playing <= 20 and tostring(server.id) ~= game.JobId then
                table.insert(candidates, server)
            end
        end
        if #candidates > 0 then
            local target = candidates[math.random(1, #candidates)]
            TeleportService:TeleportToPlaceInstance(PLACE_ID, target.id, player)
            return
        end
        for _, server in ipairs(data.data) do
            if server.playing < server.maxPlayers and tostring(server.id) ~= game.JobId then
                TeleportService:TeleportToPlaceInstance(PLACE_ID, server.id, player)
                return
            end
        end
    end
    TeleportService:Teleport(PLACE_ID, player)
end

local function smoothVariableCircle()
    print("[SERAPH] くるくる開始（超高速回収）")
    local totalAngle = math.pi * 2 * 2
    local angle = 0
    local speed = 0.011
    local minRadius = 350
    local maxRadius = 1500
    local height = 22

    while running and angle < totalAngle do
        local radiusWave = (math.sin(angle * 1.6) + 1) / 2
        local radius = minRadius + (maxRadius - minRadius) * radiusWave

        local x = CENTER.X + math.cos(angle) * radius
        local z = CENTER.Z + math.sin(angle) * radius
        hrp.CFrame = CFrame.new(x, CENTER.Y + height, z)

        local crates = getCratePrompts()
        local moneys = getDroppedMoney()

        if #crates > 0 or #moneys > 0 then
            local resumeAngle = angle

            for _, prompt in ipairs(crates) do
                if not running then break end
                spamCollect(prompt, false)
            end
            for _, item in ipairs(moneys) do
                if not running then break end
                spamCollect(item, true)
            end

            angle = resumeAngle
        end

        angle = angle + speed
        task.wait(0.03)
    end

    print("[SERAPH] 2周完了 → リス地へ")
end

local function startFarm()
    task.wait(1.2)
    if not running then return end

    local crates = getCratePrompts()
    local moneys = getDroppedMoney()
    for _, p in ipairs(crates) do spamCollect(p, false) end
    for _, m in ipairs(moneys) do spamCollect(m, true) end

    if running then
        smoothVariableCircle()
    end

    if running then
        hrp.CFrame = CFrame.new(CENTER + Vector3.new(0, 10, 0))
        task.wait(1.1)

        local crates2 = getCratePrompts()
        local moneys2 = getDroppedMoney()
        print("[SERAPH] 最終 クレート:" .. #crates2 .. " / 金:" .. #moneys2)

        if #crates2 == 0 and #moneys2 == 0 then
            print("[SERAPH] 何も無し → ホップ")
            task.wait(0.25)
            serverHop()
        else
            for _, p in ipairs(crates2) do spamCollect(p, false) end
            for _, m in ipairs(moneys2) do spamCollect(m, true) end
            task.wait(0.3)
            serverHop()
        end
    end
end

task.spawn(startFarm)

print("[SERAPH] 超高速連打版 起動完了")
