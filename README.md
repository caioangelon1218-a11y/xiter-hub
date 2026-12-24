-- ============================================================
-- Núcleo do Auto Farm Level (esqueleto de referência)
-- Depende de CommF_ do servidor, não garante funcionamento permanente
-- ============================================================

local CommF = game:GetService("ReplicatedStorage").Remotes:FindFirstChild("CommF_")
local Quests = game:GetService("ReplicatedStorage"):FindFirstChild("Quests")
local GuideData = game:GetService("ReplicatedStorage"):FindFirstChild("GuideData")

-- Estado
local FarmLevel = {
    Enabled = false,
    CurrentQuest = nil,
    CurrentMob = nil,
}

-- 1. Obter nível do jogador
local function getLevel()
    local ok, lvl = pcall(function()
        return game.Players.LocalPlayer.Data.Level.Value
    end)
    return ok and lvl or 1
end

-- 2. Selecionar missão baseada no nível
local function selectQuest(level)
    if not Quests then return nil end
    local sea = level < 700 and 1 or (level < 1500 and 2 or 3)
    local bestQuest, bestReq = nil, 0

    for _, q in pairs(Quests:GetChildren()) do
        local ok, req = pcall(function() return q.LevelReq.Value end)
        if ok and req and req <= level and req > bestReq then
            -- Ignorar missões de Boss/Especiais
            local name = q.Name
            if not name:find("Bartilo") and not name:find("Citizen") and not name:find("Impel") then
                bestQuest = q
                bestReq = req
            end
        end
    end
    return bestQuest
end

-- 3. Teleportar para NPC (usando Tween para reduzir detecção)
local function tweenTo(cframe, speed)
    local hrp = game.Players.LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local dist = (hrp.Position - cframe.Position).Magnitude
    local tween = game:GetService("TweenService"):Create(
        hrp,
        TweenInfo.new(dist / (speed or 200), Enum.EasingStyle.Linear),
        {CFrame = cframe}
    )
    tween:Play()
    tween.Completed:Wait()
end

-- 4. Aceitar missão
local function startQuest(quest)
    if not CommF or not quest then return end
    pcall(function()
        CommF:InvokeServer("StartQuest", quest.Name, quest.LevelReq.Value)
    end)
end

-- 5. Abandonar missão
local function abandonQuest()
    if not CommF then return end
    pcall(function()
        CommF:InvokeServer("AbandonQuest")
    end)
end

-- 6. Obter localização do NPC da missão
local function getQuestNPC(quest)
    -- GuideData.Data.NPCList contém coordenadas dos NPCs
    if GuideData and GuideData:FindFirstChild("Data") then
        local npcList = GuideData.Data:FindFirstChild("NPCList")
        if npcList then
            local npc = npcList:FindFirstChild(quest.Name)
            if npc and npc:FindFirstChild("CFrame") then
                return npc.CFrame.Value
            end
        end
    end
    -- Fallback: buscar em Workspace.NPCs
    for _, npc in pairs(workspace:GetChildren()) do
        if npc.Name:find(quest.Name) and npc:FindFirstChild("HumanoidRootPart") then
            return npc.HumanoidRootPart.CFrame
        end
    end
    return nil
end

-- 7. Encontrar monstro da missão
local function findMob(mobName)
    local enemies = workspace:FindFirstChild("Enemies")
    if not enemies then return nil end
    for _, mob in pairs(enemies:GetChildren()) do
        if mob.Name:find(mobName) and mob:FindFirstChild("Humanoid") and mob.Humanoid.Health > 0 then
            return mob
        end
    end
    return nil
end

-- 8. Atacar monstro (usando VirtualUser)
local function attackMob(mob)
    local hrp = game.Players.LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not hrp or not mob:FindFirstChild("HumanoidRootPart") then return end
    -- Teleportar para cima do monstro
    hrp.CFrame = mob.HumanoidRootPart.CFrame * CFrame.new(0, 25, 0)
    -- Simular clique
    local vu = game:GetService("VirtualUser")
    vu:CaptureController()
    vu:Button1Down(Vector2.new(1280, 672))
end

-- 9. Loop principal
task.spawn(function()
    while FarmLevel.Enabled do
        local level = getLevel()
        local quest = selectQuest(level)

        if quest then
            -- Verificar se já está na missão correta
            local questVisible = false
            pcall(function()
                questVisible = game.Players.LocalPlayer.PlayerGui.Main.Quest.Visible
            end)

            if not questVisible then
                -- Abandonar missão errada, teleportar para NPC, aceitar
                abandonQuest()
                local npcCF = getQuestNPC(quest)
                if npcCF then
                    tweenTo(npcCF, 200)
                    task.wait(1)
                    startQuest(quest)
                end
            else
                -- Já tem missão, encontrar e atacar monstro
                local mob = findMob(quest.Name)
                if mob then
                    attackMob(mob)
                end
            end
        end

        task.wait(0.5)
    end
end)
