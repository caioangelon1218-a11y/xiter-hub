--==============================================================
-- GODFRUIT HUB v1.1 | Blox Fruits | Client-Side Only
-- Todas as funções são reais no cliente. Sem CommF_.
--==============================================================

print("[GODFRUIT HUB] Iniciando v1.1...")

local ok, err = pcall(function()

    local Players = game:GetService("Players")
    local UserInputService = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")
    local RunService = game:GetService("RunService")
    local VirtualInputManager = game:GetService("VirtualInputManager")
    local VirtualUser = game:GetService("VirtualUser")
    local StarterGui = game:GetService("StarterGui")

    local LP = Players.LocalPlayer
    if not LP then error("LocalPlayer nil") end
    local PlayerGui = LP:WaitForChild("PlayerGui", 10)
    if not PlayerGui then error("PlayerGui nil") end

    -- Remover GUI antiga
    local old = PlayerGui:FindFirstChild("GodFruitHub")
    if old then old:Destroy() end

    -- Paleta azul neon + preto
    local C = {
        bg      = Color3.fromRGB(3, 5, 16),
        sidebar = Color3.fromRGB(4, 8, 24),
        card    = Color3.fromRGB(7, 12, 36),
        accent  = Color3.fromRGB(24, 78, 255),
        cyan    = Color3.fromRGB(110, 215, 255),
        text    = Color3.fromRGB(226, 238, 255),
        sub     = Color3.fromRGB(140, 160, 190),
        off     = Color3.fromRGB(60, 70, 90),
        danger  = Color3.fromRGB(255, 60, 90),
        ok      = Color3.fromRGB(60, 220, 140),
    }

    -- Estado global
    local State = {
        walkSpeed = 16,
        jumpPower = 50,
        infiniteJump = false,
        fly = false,
        flySpeed = 60,
        noclip = false,
        esp = false,
        espDist = 800,
        espList = {},
        autoClick = false,
        currentSea = 1,
    }

    -- Helpers
    local function new(class, props, parent)
        local o = Instance.new(class)
        for k, v in pairs(props or {}) do o[k] = v end
        if parent then o.Parent = parent end
        return o
    end

    local function corner(p, r)
        new("UICorner", {CornerRadius = UDim.new(0, r or 8)}, p)
    end

    local function stroke(p, color, thickness)
        return new("UIStroke", {
            Color = color or C.accent,
            Thickness = thickness or 1,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
        }, p)
    end

    local function getHum()
        local ch = LP.Character
        return ch and ch:FindFirstChildOfClass("Humanoid") or nil
    end

    local function getHRP()
        local ch = LP.Character
        return ch and ch:FindFirstChild("HumanoidRootPart") or nil
    end

    -- Aguardar personagem
    if not LP.Character then
        print("[GODFRUIT HUB] Aguardando personagem...")
        LP.CharacterAdded:Wait()
    end
    print("[GODFRUIT HUB] Personagem:", LP.Character.Name)

    --======================= DETECTAR SEA =======================
    local function detectSea()
        local map = workspace:FindFirstChild("Map")
        if map then
            if map:FindFirstChild("MysticIsland") or map:FindFirstChild("Port Town") then
                return 3
            elseif map:FindFirstChild("FountainOfStrength") or map:FindFirstChild("Kingdom of Rose") then
                return 2
            end
        end
        return 1
    end
    State.currentSea = detectSea()
    print("[GODFRUIT HUB] Sea detectado:", State.currentSea)

    --======================= GUI =======================
    local gui = new("ScreenGui", {
        Name = "GodFruitHub",
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        IgnoreGuiInset = true,
    }, PlayerGui)

    local W, H = 660, 440
    local main = new("Frame", {
        Name = "Main",
        Size = UDim2.new(0, W, 0, H),
        Position = UDim2.new(0.5, -W/2, 0.5, -H/2),
        BackgroundColor3 = C.bg,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, gui)
    corner(main, 14)
    stroke(main, C.accent, 1.5)

    -- Top bar
    local topbar = new("Frame", {
        Name = "TopBar",
        Size = UDim2.new(1, 0, 0, 44),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, main)
    corner(topbar, 14)
    new("Frame", {
        Size = UDim2.new(1, 0, 0, 20),
        Position = UDim2.new(0, 0, 1, -20),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, topbar)

    new("TextLabel", {
        Size = UDim2.new(0, 240, 1, 0),
        Position = UDim2.new(0, 14, 0, 0),
        BackgroundTransparency = 1,
        Text = "GODFRUIT HUB",
        Font = Enum.Font.GothamBlack,
        TextSize = 18,
        TextColor3 = C.cyan,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, topbar)

    local minBtn = new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28),
        Position = UDim2.new(1, -70, 0.5, -14),
        BackgroundColor3 = C.card,
        Text = "—",
        Font = Enum.Font.GothamBold,
        TextSize = 16,
        TextColor3 = C.text,
        BorderSizePixel = 0,
        AutoButtonColor = false,
    }, topbar)
    corner(minBtn, 6); stroke(minBtn, C.accent, 1)

    local closeBtn = new("TextButton", {
        Size = UDim2.new(0, 28, 0, 28),
        Position = UDim2.new(1, -36, 0.5, -14),
        BackgroundColor3 = C.card,
        Text = "×",
        Font = Enum.Font.GothamBold,
        TextSize = 18,
        TextColor3 = C.danger,
        BorderSizePixel = 0,
        AutoButtonColor = false,
    }, topbar)
    corner(closeBtn, 6); stroke(closeBtn, C.danger, 1)

    -- Body
    local body = new("Frame", {
        Size = UDim2.new(1, 0, 1, -44),
        Position = UDim2.new(0, 0, 0, 44),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, main)

    -- Sidebar
    local sidebar = new("Frame", {
        Size = UDim2.new(0, 130, 1, 0),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, body)
    new("UIListLayout", {
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
    }, sidebar)
    new("UIPadding", {
        PaddingTop = UDim.new(0, 12),
        PaddingLeft = UDim.new(0, 8),
        PaddingRight = UDim.new(0, 8),
    }, sidebar)

    -- Content
    local content = new("Frame", {
        Size = UDim2.new(1, -130, 1, 0),
        Position = UDim2.new(0, 130, 0, 0),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, body)

    local pages = {}
    local currentPage = nil

    local function showPage(name)
        for n, p in pairs(pages) do p.Visible = (n == name) end
        currentPage = name
    end

    local function makePage(name)
        local p = new("ScrollingFrame", {
            Name = name,
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            ScrollBarThickness = 4,
            ScrollBarImageColor3 = C.accent,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
        }, content)
        new("UIListLayout", {
            Padding = UDim.new(0, 8),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, p)
        new("UIPadding", {
            PaddingTop = UDim.new(0, 12),
            PaddingBottom = UDim.new(0, 12),
            PaddingLeft = UDim.new(0, 12),
            PaddingRight = UDim.new(0, 12),
        }, p)
        pages[name] = p
        return p
    end

    -- Componentes
    local function makeSection(parent, title)
        local s = new("Frame", {
            Size = UDim2.new(1, 0, 0, 26),
            BackgroundTransparency = 1,
        }, parent)
        new("TextLabel", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            Text = title,
            Font = Enum.Font.GothamBlack,
            TextSize = 12,
            TextColor3 = C.cyan,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, s)
        return s
    end

    local function makeRow(parent)
        local r = new("Frame", {
            Size = UDim2.new(1, 0, 0, 38),
            BackgroundColor3 = C.card,
            BorderSizePixel = 0,
        }, parent)
        corner(r, 8)
        stroke(r, Color3.fromRGB(20, 40, 90), 1)
        return r
    end

    local function makeToggle(parent, label, default, callback)
        local row = makeRow(parent)
        new("TextLabel", {
            Size = UDim2.new(1, -80, 1, 0),
            Position = UDim2.new(0, 12, 0, 0),
            BackgroundTransparency = 1,
            Text = label,
            Font = Enum.Font.Gotham,
            TextSize = 13,
            TextColor3 = C.text,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, row)

        local sw = new("Frame", {
            Size = UDim2.new(0, 44, 0, 22),
            Position = UDim2.new(1, -56, 0.5, -11),
            BackgroundColor3 = default and C.accent or C.off,
            BorderSizePixel = 0,
        }, row)
        corner(sw, 11); stroke(sw, C.accent, 1)

        local knob = new("Frame", {
            Size = UDim2.new(0, 16, 0, 16),
            Position = UDim2.new(0, default and 24 or 3, 0.5, -8),
            BackgroundColor3 = C.text,
            BorderSizePixel = 0,
        }, sw)
        corner(knob, 8)

        local on = default
        local function set(v)
            on = v
            TweenService:Create(sw, TweenInfo.new(0.15), {
                BackgroundColor3 = on and C.accent or C.off,
            }):Play()
            TweenService:Create(knob, TweenInfo.new(0.15), {
                Position = UDim2.new(0, on and 24 or 3, 0.5, -8),
            }):Play()
            if callback then
                local ok2, e2 = pcall(callback, on)
                if not ok2 then warn("[GFH] toggle:", e2) end
            end
        end

        local btn = new("TextButton", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            Text = "",
        }, row)
        btn.MouseButton1Click:Connect(function() set(not on) end)
        return row, set
    end

    local function makeSlider(parent, label, min, max, default, callback)
        local row = new("Frame", {
            Size = UDim2.new(1, 0, 0, 52),
            BackgroundColor3 = C.card,
            BorderSizePixel = 0,
        }, parent)
        corner(row, 8); stroke(row, Color3.fromRGB(20, 40, 90), 1)

        new("TextLabel", {
            Size = UDim2.new(1, -60, 0, 18),
            Position = UDim2.new(0, 12, 0, 5),
            BackgroundTransparency = 1,
            Text = label,
            Font = Enum.Font.Gotham,
            TextSize = 13,
            TextColor3 = C.text,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, row)

        local val = new("TextLabel", {
            Size = UDim2.new(0, 50, 0, 18),
            Position = UDim2.new(1, -60, 0, 5),
            BackgroundTransparency = 1,
            Text = tostring(default),
            Font = Enum.Font.GothamBold,
            TextSize = 13,
            TextColor3 = C.cyan,
            TextXAlignment = Enum.TextXAlignment.Right,
        }, row)

        local track = new("Frame", {
            Size = UDim2.new(1, -24, 0, 6),
            Position = UDim2.new(0, 12, 0, 32),
            BackgroundColor3 = C.off,
            BorderSizePixel = 0,
        }, row)
        corner(track, 3)

        local fill = new("Frame", {
            Size = UDim2.new((default - min) / (max - min), 0, 1, 0),
            BackgroundColor3 = C.accent,
            BorderSizePixel = 0,
        }, track)
        corner(fill, 3)

        local knob = new("Frame", {
            Size = UDim2.new(0, 12, 0, 12),
            Position = UDim2.new((default - min) / (max - min), -6, 0.5, -6),
            BackgroundColor3 = C.cyan,
            BorderSizePixel = 0,
        }, track)
        corner(knob, 6)

        local dragging = false
        local function set(v)
            v = math.clamp(v, min, max)
            local a = (v - min) / (max - min)
            fill.Size = UDim2.new(a, 0, 1, 0)
            knob.Position = UDim2.new(a, -6, 0.5, -6)
            val.Text = tostring(math.floor(v))
            if callback then
                local ok2, e2 = pcall(callback, v)
                if not ok2 then warn("[GFH] slider:", e2) end
            end
        end

        track.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging = true
            end
        end)
        UserInputService.InputEnded:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging = false
            end
        end)
        UserInputService.InputChanged:Connect(function(i)
            if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
                local rel = (i.Position.X - track.AbsolutePosition.X) / track.AbsoluteSize.X
                set(min + (max - min) * rel)
            end
        end)

        return row, set
    end

    local function makeButton(parent, label, callback, color)
        local b = new("TextButton", {
            Size = UDim2.new(1, 0, 0, 36),
            BackgroundColor3 = C.card,
            Text = label,
            Font = Enum.Font.GothamBold,
            TextSize = 13,
            TextColor3 = C.text,
            BorderSizePixel = 0,
            AutoButtonColor = false,
        }, parent)
        corner(b, 8); stroke(b, color or C.accent, 1)

        local function tc(target, dur)
            TweenService:Create(b, TweenInfo.new(dur or 0.15), {BackgroundColor3 = target}):Play()
        end

        b.MouseEnter:Connect(function() tc(Color3.fromRGB(20, 40, 100)) end)
        b.MouseLeave:Connect(function() tc(C.card) end)
        b.MouseButton1Click:Connect(function()
            tc(C.accent, 0.08)
            task.delay(0.1, function() tc(C.card, 0.2) end)
            if callback then
                local ok2, e2 = pcall(callback)
                if not ok2 then warn("[GFH] button:", e2) end
            end
        end)
        return b
    end

    -- Sidebar
    local function sidebarBtn(name)
        local b = new("TextButton", {
            Size = UDim2.new(1, 0, 0, 34),
            BackgroundColor3 = C.card,
            Text = name,
            Font = Enum.Font.GothamBold,
            TextSize = 12,
            TextColor3 = C.text,
            BorderSizePixel = 0,
            AutoButtonColor = false,
        }, sidebar)
        corner(b, 8); stroke(b, Color3.fromRGB(20, 40, 90), 1)

        b.MouseEnter:Connect(function()
            TweenService:Create(b, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(20, 40, 100)}):Play()
        end)
        b.MouseLeave:Connect(function()
            if currentPage ~= name then
                TweenService:Create(b, TweenInfo.new(0.15), {BackgroundColor3 = C.card}):Play()
            end
        end)
        b.MouseButton1Click:Connect(function()
            showPage(name)
            for _, ch in pairs(sidebar:GetChildren()) do
                if ch:IsA("TextButton") then
                    TweenService:Create(ch, TweenInfo.new(0.15), {
                        BackgroundColor3 = (ch.Text == name) and C.accent or C.card,
                    }):Play()
                end
            end
        end)
        return b
    end

    local pageNames = {"PLAYER", "FARM", "TELEPORT", "COMBAT", "SETTINGS"}
    for _, n in ipairs(pageNames) do sidebarBtn(n) end
    for _, n in ipairs(pageNames) do makePage(n) end

    -- Drag
    local dragging, dragStart, startPos = false, nil, nil
    topbar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = i.Position
            startPos = main.Position
            i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    UserInputService.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end)

    -- Minimize / close
    local minimized = false
    minBtn.MouseButton1Click:Connect(function()
        minimized = not minimized
        body.Visible = not minimized
        main.Size = minimized and UDim2.new(0, W, 0, 44) or UDim2.new(0, W, 0, H)
        minBtn.Text = minimized and "+" or "—"
    end)
    closeBtn.MouseButton1Click:Connect(function()
        gui:Destroy()
        print("[GODFRUIT HUB] Fechado")
    end)

    --======================= PLAYER =======================
    local pPlayer = pages["PLAYER"]
    makeSection(pPlayer, "MOVIMENTO")

    makeSlider(pPlayer, "WalkSpeed", 16, 250, 16, function(v)
        State.walkSpeed = v
        local h = getHum()
        if h then h.WalkSpeed = v end
    end)

    makeSlider(pPlayer, "JumpPower", 50, 500, 50, function(v)
        State.jumpPower = v
        local h = getHum()
        if h then
            h.UseJumpPower = true
            h.JumpPower = v
        end
    end)

    makeToggle(pPlayer, "Infinite Jump", false, function(on)
        State.infiniteJump = on
    end)

    makeToggle(pPlayer, "Fly", false, function(on)
        State.fly = on
        local ch = LP.Character
        if not ch then return end
        local hrp = ch:FindFirstChild("HumanoidRootPart")
        if not hrp then return end

        if on then
            local bv = new("BodyVelocity", {
                Name = "GFH_Fly",
                Velocity = Vector3.zero,
                MaxForce = Vector3.new(1e5, 1e5, 1e5),
                P = 1e4,
            }, hrp)
            new("BodyGyro", {
                Name = "GFH_Gyro",
                D = 100, P = 10000,
                MaxTorque = Vector3.new(1e5, 1e5, 1e5),
                CFrame = hrp.CFrame,
            }, hrp)

            task.spawn(function()
                while State.fly and bv.Parent do
                    local cam = workspace.CurrentCamera
                    if cam then
                        local fwd = cam.CFrame.LookVector
                        local right = cam.CFrame.RightVector
                        local move = Vector3.zero
                        if UserInputService:IsKeyDown(Enum.KeyCode.W) then move = move + fwd end
                        if UserInputService:IsKeyDown(Enum.KeyCode.S) then move = move - fwd end
                        if UserInputService:IsKeyDown(Enum.KeyCode.D) then move = move + right end
                        if UserInputService:IsKeyDown(Enum.KeyCode.A) then move = move - right end
                        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move = move + Vector3.new(0, 1, 0) end
                        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then move = move - Vector3.new(0, 1, 0) end
                        bv.Velocity = move.Magnitude > 0 and move.Unit * State.flySpeed or Vector3.zero
                        local bg = hrp:FindFirstChild("GFH_Gyro")
                        if bg then
                            bg.CFrame = CFrame.new(hrp.Position, hrp.Position + Vector3.new(fwd.X, 0, fwd.Z))
                        end
                    end
                    RunService.RenderStepped:Wait()
                end
            end)
        else
            local hrp2 = getHRP()
            if hrp2 then
                local bv = hrp2:FindFirstChild("GFH_Fly"); if bv then bv:Destroy() end
                local bg = hrp2:FindFirstChild("GFH_Gyro"); if bg then bg:Destroy() end
            end
        end
    end)

    makeSlider(pPlayer, "Fly Speed", 20, 300, 60, function(v) State.flySpeed = v end)

    makeToggle(pPlayer, "Noclip", false, function(on)
        State.noclip = on
    end)

    makeButton(pPlayer, "Aplicar WalkSpeed", function()
        local h = getHum()
        if h then h.WalkSpeed = State.walkSpeed; print("[GFH] WalkSpeed:", State.walkSpeed) end
    end, C.ok)

    makeButton(pPlayer, "Aplicar JumpPower", function()
        local h = getHum()
        if h then h.UseJumpPower = true; h.JumpPower = State.jumpPower; print("[GFH] JumpPower:", State.jumpPower) end
    end, C.ok)

    --======================= FARM =======================
    local pFarm = pages["FARM"]
    makeSection(pFarm, "ESP")

    makeToggle(pFarm, "ESP Inimigos", false, function(on)
        State.esp = on
        if not on then
            for _, g in pairs(State.espList) do
                if g and g.Parent then g:Destroy() end
            end
            State.espList = {}
        end
    end)

    makeSlider(pFarm, "ESP Distância", 100, 2000, 800, function(v) State.espDist = v end)

    --======================= TELEPORT =======================
    local pTp = pages["TELEPORT"]

    -- Dados de teleporte (coordenadas de scripts de código aberto)
    local TP_DATA = {
        [1] = {
            {"Starter Island", CFrame.new(1098, 16, 1433)},
            {"Jungle", CFrame.new(-1614, 36, 146)},
            {"Pirate Village", CFrame.new(-1144, 5, 3825)},
            {"Desert", CFrame.new(944, 21, 4373)},
            {"Frozen Village", CFrame.new(1348, 105, -1320)},
            {"Marine Fortress", CFrame.new(-4915, 51, 4281)},
            {"Skylands", CFrame.new(-4869, 733, -2667)},
            {"Prison", CFrame.new(4875, 6, 735)},
            {"Colosseum", CFrame.new(-1428, 7, -2793)},
            {"Magma Village", CFrame.new(-5248, 13, 8505)},
            {"Underwater City", CFrame.new(-2850, 7, 5355)},
            {"Upper Skylands", CFrame.new(-7895, 5547, -380)},
            {"Fountain City", CFrame.new(0, 0, 0)}, -- coordenada não disponível
        },
        [2] = {
            {"Kingdom of Rose", CFrame.new(-390, 358, 1400)},
            {"Cafe", CFrame.new(424, 211, -428)},
            {"Green Zone", CFrame.new(-2258, 73, -2696)},
            {"Graveyard", CFrame.new(-5552, 194, -776)},
            {"Snow Mountain", CFrame.new(752, 408, -5277)},
            {"Hot and Cold", CFrame.new(-5897, 18, -5096)},
            {"Cursed Ship", CFrame.new(919, 125, 32869)},
            {"Ice Castle", CFrame.new(5505, 40, -6178)},
            {"Forgotten Island", CFrame.new(-3050, 240, -10178)},
            {"Dark Arena", CFrame.new(3494, 13, -3259)},
            {"Mansion", CFrame.new(-317, 331, 597)},
            {"Factory", CFrame.new(-11, 29, 2771)},
        },
        [3] = {
            {"Port Town", CFrame.new(-293, 19, 5465)},
            {"Hydra Island", CFrame.new(5225, 25, -110)},
            {"Great Tree", CFrame.new(2260, 25, -6700)},
            {"Floating Turtle", CFrame.new(-13274, 531, -7579)},
            {"Castle on the Sea", CFrame.new(-5500, 300, -2900)},
            {"Haunted Castle", CFrame.new(-9513, 154, -7455)},
            {"Sea of Treats", CFrame.new(-1906, 50, -11017)},
            {"Tiki Outpost", CFrame.new(0, 0, 0)}, -- coordenada não disponível
        },
    }

    -- Sub-páginas de teleporte por Sea
    local tpPages = {}
    local tpCurrentSea = State.currentSea

    local function showTpSea(sea)
        tpCurrentSea = sea
        for s, p in pairs(tpPages) do p.Visible = (s == sea) end
    end

    -- Botões de seleção de Sea
    local seaBar = new("Frame", {
        Size = UDim2.new(1, 0, 0, 32),
        BackgroundTransparency = 1,
    }, pTp)
    new("UIListLayout", {
        FillDirection = Enum.FillDirection.Horizontal,
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, seaBar)

    for _, sea in ipairs({1, 2, 3}) do
        local b = new("TextButton", {
            Size = UDim2.new(0, 70, 1, 0),
            BackgroundColor3 = (sea == tpCurrentSea) and C.accent or C.card,
            Text = "SEA " .. sea,
            Font = Enum.Font.GothamBold,
            TextSize = 12,
            TextColor3 = C.text,
            BorderSizePixel = 0,
            AutoButtonColor = false,
        }, seaBar)
        corner(b, 6); stroke(b, C.accent, 1)
        b.MouseButton1Click:Connect(function()
            showTpSea(sea)
            for _, ch in pairs(seaBar:GetChildren()) do
                if ch:IsA("TextButton") then
                    TweenService:Create(ch, TweenInfo.new(0.15), {
                        BackgroundColor3 = (ch.Text == "SEA " .. sea) and C.accent or C.card,
                    }):Play()
                end
            end
        end)
    end

    -- Criar sub-páginas
    for sea = 1, 3 do
        local sp = new("ScrollingFrame", {
            Name = "Sea" .. sea,
            Size = UDim2.new(1, 0, 1, -36),
            Position = UDim2.new(0, 0, 0, 36),
            BackgroundTransparency = 1,
            BorderSizePixel = 0,
            ScrollBarThickness = 4,
            ScrollBarImageColor3 = C.accent,
            CanvasSize = UDim2.new(0, 0, 0, 0),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            Visible = (sea == tpCurrentSea),
        }, pTp)
        new("UIListLayout", {
            Padding = UDim.new(0, 6),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, sp)
        tpPages[sea] = sp

        local islands = TP_DATA[sea] or {}
        for _, isl in ipairs(islands) do
            local name, cf = isl[1], isl[2]
            makeButton(sp, name, function()
                local hrp = getHRP()
                if hrp then
                    hrp.CFrame = cf
                    print("[GFH] Teleportado:", name, "(Sea " .. sea .. ")")
                end
            end)
        end
    end

    --======================= COMBAT =======================
    local pCombat = pages["COMBAT"]
    makeSection(pCombat, "COMBATE")

    makeToggle(pCombat, "Auto Clicker", false, function(on)
        State.autoClick = on
        if on then
            task.spawn(function()
                while State.autoClick and gui.Parent do
                    pcall(function()
                        VirtualInputManager:SendMouseButtonEvent(0, 0, 0, true, game, 1)
                    end)
                    task.wait(0.05)
                end
            end)
        end
    end)

    --======================= SETTINGS =======================
    local pSet = pages["SETTINGS"]
    makeSection(pSet, "INTERFACE")

    makeButton(pSet, "Redefinir Posição da Janela", function()
        main.Position = UDim2.new(0.5, -W/2, 0.5, -H/2)
    end)

    makeButton(pSet, "Minimizar Interface", function()
        minimized = true
        body.Visible = false
        main.Size = UDim2.new(0, W, 0, 44)
        minBtn.Text = "+"
    end)

    makeButton(pSet, "Restaurar Interface", function()
        minimized = false
        body.Visible = true
        main.Size = UDim2.new(0, W, 0, H)
        minBtn.Text = "—"
    end)

    makeButton(pSet, "Fechar Hub", function() gui:Destroy() end, C.danger)

    makeSection(pSet, "INFORMAÇÕES")
    local info = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 70),
        BackgroundColor3 = C.card,
        Text = "GODFRUIT HUB v1.1\nCliente apenas • Sem CommF_\nSea atual: " .. State.currentSea,
        Font = Enum.Font.Gotham,
        TextSize = 12,
        TextColor3 = C.sub,
        TextWrapped = true,
        BorderSizePixel = 0,
    }, pSet)
    corner(info, 8); stroke(info, C.accent, 1)

    showPage("PLAYER")

    --======================= LOOPS =======================
    -- WalkSpeed/JumpPower contínuo
    task.spawn(function()
        while gui.Parent do
            local h = getHum()
            if h then
                if State.walkSpeed and h.WalkSpeed ~= State.walkSpeed then
                    h.WalkSpeed = State.walkSpeed
                end
               
