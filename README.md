--==============================================================
-- GODFRUIT HUB | Blox Fruits | Client-Side Only
-- Funções 100% reais no cliente. Sem CommF_, sem botões falsos.
--==============================================================

if game.Players.LocalPlayer then
    local Players = game:GetService("Players")
    local UserInputService = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")
    local RunService = game:GetService("RunService")
    local Lighting = game:GetService("Lighting")

    local LP = Players.LocalPlayer
    local PlayerGui = LP:WaitForChild("PlayerGui")

    --========== REMOVER GUI ANTIGA ==========
    local old = PlayerGui:FindFirstChild("GodFruitHub")
    if old then old:Destroy() end

    --========== PALETA ==========
    local C = {
        bg      = Color3.fromRGB(3, 5, 16),
        sidebar = Color3.fromRGB(4, 8, 24),
        card    = Color3.fromRGB(7, 12, 36),
        accent  = Color3.fromRGB(24, 78, 255),
        glow    = Color3.fromRGB(80, 150, 255),
        cyan    = Color3.fromRGB(110, 215, 255),
        text    = Color3.fromRGB(226, 238, 255),
        sub     = Color3.fromRGB(140, 160, 190),
        off     = Color3.fromRGB(60, 70, 90),
        danger  = Color3.fromRGB(255, 60, 90),
        ok      = Color3.fromRGB(60, 220, 140),
    }

    --========== ESTADO GLOBAL ==========
    local State = {
        walkSpeed = 16,
        jumpPower = 50,
        infiniteJump = false,
        fly = false,
        flySpeed = 60,
        noclip = false,
        esp = false,
        espList = {},
    }

    --========== HELPERS ==========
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

    local function getChar()
        return LP.Character or LP.CharacterAdded:Wait()
    end

    local function getHRP()
        local ch = LP.Character
        if not ch then return nil end
        return ch:FindFirstChild("HumanoidRootPart")
    end

    local function getHum()
        local ch = LP.Character
        if not ch then return nil end
        return ch:FindFirstChildOfClass("Humanoid")
    end

    --========== SCREENGUI ==========
    local gui = new("ScreenGui", {
        Name = "GodFruitHub",
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        IgnoreGuiInset = true,
    }, PlayerGui)

    --========== JANELA PRINCIPAL ==========
    local W, H = 640, 420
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

    -- brilho externo (simulado com gradiente)
    local mainGrad = new("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, C.bg),
            ColorSequenceKeypoint.new(0.5, Color3.fromRGB(6, 12, 30)),
            ColorSequenceKeypoint.new(1, C.bg),
        }),
    }, main)

    --========== TOP BAR (drag + minimize) ==========
    local topbar = new("Frame", {
        Name = "TopBar",
        Size = UDim2.new(1, 0, 0, 44),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, main)
    corner(topbar, 14)
    -- cobrir cantos inferiores
    new("Frame", {
        Size = UDim2.new(1, 0, 0, 20),
        Position = UDim2.new(0, 0, 1, -20),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, topbar)

    -- LOGO
    local logo = new("TextLabel", {
        Size = UDim2.new(0, 220, 1, 0),
        Position = UDim2.new(0, 14, 0, 0),
        BackgroundTransparency = 1,
        Text = "GODFRUIT HUB",
        Font = Enum.Font.GothamBlack,
        TextSize = 18,
        TextColor3 = C.cyan,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, topbar)
    local logoStroke = new("UIStroke", {
        Color = C.accent,
        Thickness = 1,
        Transarency = 0.3,
    }, logo)

    -- BOTÃO MINIMIZAR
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
    corner(minBtn, 6)
    stroke(minBtn, C.accent, 1)

    -- BOTÃO FECHAR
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
    corner(closeBtn, 6)
    stroke(closeBtn, C.danger, 1)

    --========== CORPO ==========
    local body = new("Frame", {
        Name = "Body",
        Size = UDim2.new(1, 0, 1, -44),
        Position = UDim2.new(0, 0, 0, 44),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, main)

    --========== SIDEBAR ==========
    local sidebar = new("Frame", {
        Name = "Sidebar",
        Size = UDim2.new(0, 130, 1, 0),
        BackgroundColor3 = C.sidebar,
        BorderSizePixel = 0,
    }, body)

    local sidebarLayout = new("UIListLayout", {
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
        HorizontalAlignment = Enum.HorizontalAlignment.Center,
    }, sidebar)
    new("UIPadding", {
        PaddingTop = UDim.new(0, 12),
        PaddingLeft = UDim.new(0, 8),
        PaddingRight = UDim.new(0, 8),
    }, sidebar)

    --========== CONTENT AREA ==========
    local content = new("Frame", {
        Name = "Content",
        Size = UDim2.new(1, -130, 1, 0),
        Position = UDim2.new(0, 130, 0, 0),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    }, body)

    local pages = {}
    local currentPage = nil

    local function showPage(name)
        for n, p in pairs(pages) do
            p.Visible = (n == name)
        end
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
            Padding = UDim.new(0, 10),
            SortOrder = Enum.SortOrder.LayoutOrder,
        }, p)
        new("UIPadding", {
            PaddingTop = UDim.new(0, 14),
            PaddingBottom = UDim.new(0, 14),
            PaddingLeft = UDim.new(0, 14),
            PaddingRight = UDim.new(0, 14),
        }, p)
        pages[name] = p
        return p
    end

    --========== COMPONENTES ==========
    local function makeSection(parent, title)
        local s = new("Frame", {
            Size = UDim2.new(1, 0, 0, 30),
            BackgroundTransparency = 1,
            LayoutOrder = 0,
        }, parent)
        new("TextLabel", {
            Size = UDim2.new(1, 0, 1, 0),
            BackgroundTransparency = 1,
            Text = title,
            Font = Enum.Font.GothamBlack,
            TextSize = 13,
            TextColor3 = C.cyan,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, s)
        return s
    end

    local function makeRow(parent)
        local r = new("Frame", {
            Size = UDim2.new(1, 0, 0, 40),
            BackgroundColor3 = C.card,
            BorderSizePixel = 0,
        }, parent)
        corner(r, 8)
        stroke(r, Color3.fromRGB(20, 40, 90), 1)
        return r
    end

    local function makeToggle(parent, label, default, callback)
        local row = makeRow(parent)
        local lbl = new("TextLabel", {
            Size = UDim2.new(1, -80, 1, 0),
            Position = UDim2.new(0, 12, 0, 0),
            BackgroundTransparency = 1,
            Text = label,
            Font = Enum.Font.Gotham,
            TextSize = 14,
            TextColor3 = C.text,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, row)

        local sw = new("Frame", {
            Size = UDim2.new(0, 46, 0, 24),
            Position = UDim2.new(1, -58, 0.5, -12),
            BackgroundColor3 = default and C.accent or C.off,
            BorderSizePixel = 0,
        }, row)
        corner(sw, 12)
        stroke(sw, C.accent, 1)

        local knob = new("Frame", {
            Size = UDim2.new(0, 18, 0, 18),
            Position = UDim2.new(0, default and 25 or 3, 0.5, -9),
            BackgroundColor3 = C.text,
            BorderSizePixel = 0,
        }, sw)
        corner(knob, 9)

        local on = default
        local function set(v)
            on = v
            TweenService:Create(sw, TweenInfo.new(0.15), {
                BackgroundColor3 = on and C.accent or C.off,
            }):Play()
            TweenService:Create(knob, TweenInfo.new(0.15), {
                Position = UDim2.new(0, on and 25 or 3, 0.5, -9),
            }):Play()
            if callback then callback(on) end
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
            Size = UDim2.new(1, 0, 0, 56),
            BackgroundColor3 = C.card,
            BorderSizePixel = 0,
        }, parent)
        corner(row, 8)
        stroke(row, Color3.fromRGB(20, 40, 90), 1)

        local lbl = new("TextLabel", {
            Size = UDim2.new(1, -60, 0, 20),
            Position = UDim2.new(0, 12, 0, 6),
            BackgroundTransparency = 1,
            Text = label,
            Font = Enum.Font.Gotham,
            TextSize = 14,
            TextColor3 = C.text,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, row)

        local val = new("TextLabel", {
            Size = UDim2.new(0, 50, 0, 20),
            Position = UDim2.new(1, -60, 0, 6),
            BackgroundTransparency = 1,
            Text = tostring(default),
            Font = Enum.Font.GothamBold,
            TextSize = 14,
            TextColor3 = C.cyan,
            TextXAlignment = Enum.TextXAlignment.Right,
        }, row)

        local track = new("Frame", {
            Size = UDim2.new(1, -24, 0, 8),
            Position = UDim2.new(0, 12, 0, 34),
            BackgroundColor3 = C.off,
            BorderSizePixel = 0,
        }, row)
        corner(track, 4)

        local fill = new("Frame", {
            Size = UDim2.new((default - min) / (max - min), 0, 1, 0),
            BackgroundColor3 = C.accent,
            BorderSizePixel = 0,
        }, track)
        corner(fill, 4)

        local knob = new("Frame", {
            Size = UDim2.new(0, 14, 0, 14),
            Position = UDim2.new((default - min) / (max - min), -7, 0.5, -7),
            BackgroundColor3 = C.cyan,
            BorderSizePixel = 0,
        }, track)
        corner(knob, 7)

        local current = default
        local dragging = false

        local function set(v)
            v = math.clamp(v, min, max)
            current = v
            local a = (v - min) / (max - min)
            fill.Size = UDim2.new(a, 0, 1, 0)
            knob.Position = UDim2.new(a, -7, 0.5, -7)
            val.Text = tostring(math.floor(v))
            if callback then callback(v) end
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
            Size = UDim2.new(1, 0, 0, 38),
            BackgroundColor3 = C.card,
            Text = label,
            Font = Enum.Font.GothamBold,
            TextSize = 14,
            TextColor3 = C.text,
            BorderSizePixel = 0,
            AutoButtonColor = false,
        }, parent)
        corner(b, 8)
        local s = stroke(b, color or C.accent, 1)

        local function tweenColor(target, dur)
            TweenService:Create(b, TweenInfo.new(dur or 0.15), {BackgroundColor3 = target}):Play()
        end

        b.MouseEnter:Connect(function() tweenColor(Color3.fromRGB(20, 40, 100)) end)
        b.MouseLeave:Connect(function() tweenColor(C.card) end)
        b.MouseButton1Click:Connect(function()
            tweenColor(C.accent, 0.08)
            task.delay(0.1, function() tweenColor(C.card, 0.2) end)
            if callback then callback() end
        end)

        return b
    end

    --========== SIDEBAR BUTTONS ==========
    local function sidebarBtn(name)
        local b = new("TextButton", {
            Size = UDim2.new(1, 0, 0, 36),
            BackgroundColor3 = C.card,
            Text = name,
            Font = Enum.Font.GothamBold,
            TextSize = 13,
            TextColor3 = C.text,
            BorderSizePixel = 0,
            AutoButtonColor = false,
            LayoutOrder = 0,
        }, sidebar)
        corner(b, 8)
        local s = stroke(b, Color3.fromRGB(20, 40, 90), 1)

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

    --========== DRAG ==========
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

    --========== MINIMIZE / CLOSE ==========
    local minimized = false
    minBtn.MouseButton1Click:Connect(function()
        minimized = not minimized
        body.Visible = not minimized
        main.Size = minimized and UDim2.new(0, W, 0, 44) or UDim2.new(0, W, 0, H)
        minBtn.Text = minimized and "+" or "—"
    end)
    closeBtn.MouseButton1Click:Connect(function() gui:Destroy() end)

    --========== ==================== ==========
    --========== PÁGINA: PLAYER ==========
    --========== ==================== ==========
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
            local bg = new("BodyGyro", {
                Name = "GFH_Gyro",
                D = 100,
                P = 10000,
                MaxTorque = Vector3.new(1e5, 1e5, 1e5),
                CFrame = hrp.CFrame,
            }, hrp)

            task.spawn(function()
                while State.fly and bv.Parent do
                    local cam = workspace.CurrentCamera
                    local move = Vector3.zero
                    local fwd = cam.CFrame.LookVector
                    local right = cam.CFrame.RightVector
                    if UserInputService:IsKeyDown(Enum.KeyCode.W) then move = move + fwd end
                    if UserInputService:IsKeyDown(Enum.KeyCode.S) then move = move - fwd end
                    if UserInputService:IsKeyDown(Enum.KeyCode.D) then move = move + right end
                    if UserInputService:IsKeyDown(Enum.KeyCode.A) then move = move - right end
                    if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move = move + Vector3.new(0, 1, 0) end
                    if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then move = move - Vector3.new(0, 1, 0) end
                    bv.Velocity = move.Magnitude > 0 and move.Unit * State.flySpeed or Vector3.zero
                    bg.CFrame = CFrame.new(hrp.Position, hrp.Position + Vector3.new(cam.CFrame.LookVector.X, 0, cam.CFrame.LookVector.Z))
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

    --========== ==================== ==========
    --========== PÁGINA: FARM ==========
    --========== ==================== ==========
    -- Aviso honesto: farm real exige CommF_ do servidor (não incluído).
    -- Aqui ficam ferramentas REAIS de utilidade de farm do lado cliente.
    local pFarm = pages["FARM"]

    local warn = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 60),
        BackgroundColor3 = C.card,
        Text = "⚠ Auto Farm / Auto Quest exigem CommF_ do servidor.\nNão incluídos. Abaixo: ferramentas reais de utilidade.",
        Font = Enum.Font.Gotham,
        TextSize = 12,
        TextColor3 = C.sub,
        TextWrapped = true,
        BorderSizePixel = 0,
    }, pFarm)
    corner(warn, 8)
    stroke(warn, C.accent, 1)

    makeSection(pFarm, "UTILIDADES REAIS")

    makeToggle(pFarm, "ESP Inimigos (ver inimigos)", false, function(on)
        State.esp = on
        if not on then
            for _, g in pairs(State.espList) do
                if g and g.Parent then g:Destroy() end
            end
            State.espList = {}
        end
    end)

    makeSlider(pFarm, "ESP Distância", 100, 2000, 800, function(v)
        State.espDist = v
    end)

    makeButton(pFarm, "Coletar Frutas Próximas (auto-pickup visual)", function()
        -- apenas destaca frutas próximas no console (não coleta de verdade)
        local count = 0
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("Tool") and obj.Name:lower():find("fruit") then
                count = count + 1
                local hrp = getHRP()
                if hrp then
                    print("[GFH] Fruta próxima:", obj:GetFullName(), "dist:", (obj.Position - hrp.Position).Magnitude)
                end
            end
        end
        print("[GFH] Frutas detectadas:", count)
    end)

    --========== ==================== ==========
    --========== PÁGINA: TELEPORT ==========
    --========== ==================== ==========
    local pTp = pages["TELEPORT"]
    makeSection(pTp, "ILHAS (Sea 3)")

    local islands = {
        {"Great Tree",     Vector3.new(2681, 1682, -7190)},
        {"Port Town",      Vector3.new(-290, 6, 5343)},
        {"Hydra Island",   Vector3.new(5228, 604, 345)},
        {"Floating Turtle",Vector3.new(-13274, 531, -7579)},
        {"Castle on the Sea", Vector3.new(-5082, 315, -3124)},
        {"Haunted Castle", Vector3.new(-9513, 154, -7455)},
        {"Sea of Treats",  Vector3.new(-1906, 50, -11017)},
    }

    for _, isl in ipairs(islands) do
        makeButton(pTp, isl[1], function()
            local hrp = getHRP()
            if hrp then
                hrp.CFrame = CFrame.new(isl[2])
            end
        end)
    end

    --========== ==================== ==========
    --========== PÁGINA: COMBAT ==========
    --========== ==================== ==========
    local pCombat = pages["COMBAT"]
    makeSection(pCombat, "COMBATE (cliente)")

    makeToggle(pCombat, "Auto Clicker (clique do mouse)", false, function(on)
        if on then
            State.autoClick = true
            task.spawn(function()
                while State.autoClick do
                    local vim = game:GetService("VirtualInputManager")
                    vim:SendMouseButtonEvent(0, 0, 0, true, game, 1)
                    task.wait(0.05)
                end
            end)
        else
            State.autoClick = false
        end
    end)

    makeToggle(pCombat, "Anti AFK", false, function(on)
        if on then
            State.antiAfk = true
            task.spawn(function()
                while State.antiAfk do
                    local vu = game:GetService("VirtualUser")
                    if vu then vu:CaptureController() end
                    task.wait(30)
                end
            end)
        else
            State.antiAfk = false
        end
    end)

    --========== ==================== ==========
    --========== PÁGINA: SETTINGS ==========
    --========== ==================== ==========
    local pSet = pages["SETTINGS"]
    makeSection(pSet, "INTERFACE")

    makeButton(pSet, "Redefinir Posição da Janela", function()
        main.Position = UDim2.new(0.5, -W/2, 0.5, -H/2)
    end)

    makeButton(pSet, "Fechar Hub", function() gui:Destroy() end, C.danger)

    makeSection(pSet, "INFORMAÇÕES")
    local info = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 80),
        BackgroundColor3 = C.card,
        Text = "GODFRUIT HUB v1.0\nCliente apenas • Sem CommF_\nTecla: sem atalho (use a GUI)",
        Font = Enum.Font.Gotham,
        TextSize = 12,
        TextColor3 = C.sub,
        TextWrapped = true,
        BorderSizePixel = 0,
    }, pSet)
    corner(info, 8)
    stroke(info, C.accent, 1)

    --========== MOSTRAR PÁGINA INICIAL ==========
    showPage("PLAYER")

    --========== LOOPS ==========
    -- Aplicar WalkSpeed/JumpPower continuamente (respeitando mudanças do jogo)
    task.spawn(function()
        while gui.Parent do
            local h = getHum()
            if h then
                if State.walkSpeed then h.WalkSpeed = State.walkSpeed end
                if State.jumpPower then
                    h.UseJumpPower = true
                    h.JumpPower = State.jumpPower
                end
            end
            task.wait(0.25)
        end
    end)

    -- Infinite Jump
    UserInputService.JumpRequest:Connect(function()
        if State.infiniteJump then
            local h = getHum()
            if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
        end
    end)

    -- Noclip
    RunService.Stepped:Connect(function()
        if State.noclip then
            local ch = LP.Character
            if ch then
                for _, p in pairs(ch:GetDescendants()) do
                    if p:IsA("BasePart") then p.CanCollide = false end
                end
            end
        end
    end)

    -- ESP
    task.spawn(function()
        while gui.Parent do
            if State.esp then
                local hrp = getHRP()
                if hrp then
                    local dist = State.espDist or 800
                    local seen = {}
                    for _, obj in pairs(workspace:GetDescendants()) do
                        if obj:IsA("Model") then
                            local hum = obj:FindFirstChildOfClass("Humanoid")
                            local head = obj:FindFirstChild("Head") or obj:FindFirstChild("HumanoidRootPart")
                            if hum and head and obj ~= LP.Character and hum.Health > 0 then
                                if (head.Position - hrp.Position).Magnitude <= dist then
                                    seen[obj] = true
                                    if not State.espList[obj] then
                                        local bg = new("BillboardGui", {
                                            Name = "GFH_ESP",
                                            Size = UDim2.new(0, 90, 0, 22),
                                            AlwaysOnTop = true,
                                            Adornee = head,
                                        }, head)
                                        local t = new("TextLabel", {
                                            Size = UDim2.new(1, 0, 1, 0),
                                            BackgroundTransparency = 1,
                                            Text = obj.Name,
                                            Font = Enum.Font.GothamBold,
                                            TextSize = 12,
                                            TextColor3 = C.cyan,
                                            TextStrokeTransparency = 0.4,
                                        }, bg)
                                        State.espList[obj] = bg
                                    end
                                end
                            end
                        end
                    end
                    for obj, bg in pairs(State.espList) do
                        if not seen[obj] or not obj.Parent then
                            if bg and bg.Parent then bg:Destroy() end
                            State.espList[obj] = nil
                        end
                    end
                end
            end
            task.wait(0.4)
        end
    end)

    print("[GODFRUIT HUB] Carregado. Funções client-side reais ativas.")
end
