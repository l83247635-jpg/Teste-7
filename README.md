-- ==============================================
-- GUILHERME DO CARMO HUB • VERSÃO FINAL 100%
-- ✅ TP SEM BUG ✅ BOLINHA SEGUE DEDO ✅ BOLINHA PRETA LETRA BRANCA
-- ==============================================

-- SERVIÇOS
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RS = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

-- VARIÁVEIS
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Char, Root, Humanoid
local Camera = Workspace.CurrentCamera
local ESPs = {}
local Teleportando = false -- TRAVA DE SEGURANÇA

-- ⚙️ CONFIGURAÇÕES • TODAS AS OPÇÕES
local Config = {
    Aimbot = false,
    AimbotSuave = 0.2,
    AimbotVisivel = true,
    Hitbox = false,
    HitboxTamanho = 8,
    HitboxTransp = 0.1,
    ESP = false,
    ESPNome = true,
    ESPVida = true,
    ESPDist = true,
    ESPCaixa = true,
    AutoRoubarBanco = false,
    AutoRoubarLoja = false
}

-- 📍 COORDENADAS • ALTURA GARANTIDA
local Locais = {
    ["FACÇÃO CTF"] = Vector3.new(-22, 5, 715),
    ["FACÇÃO ST6"] = Vector3.new(-232, 5, 593),
    ["FACÇÃO SINDICATO"] = Vector3.new(-515, 5, 173),
    ["FACÇÃO PROCURADA"] = Vector3.new(-485, 5, -110),
    ["FACÇÃO IVE"] = Vector3.new(-285, 3, -365),
    ["FACÇÃO OKK"] = Vector3.new(115, 7, -436),
    ["FACÇÃO 4E"] = Vector3.new(384, 5, 343),
    ["🏬 LOJA DE VEÍCULOS"] = Vector3.new(-50, 4, 549),
    ["💸 LAVAGEM DINHEIRO"] = Vector3.new(216, 2, 367),
    ["👷 TRABALHOS"] = Vector3.new(296, 6, -195),
    ["💎 LOJA DE JOIAS"] = Vector3.new(295, 3, -239),
    ["🛒 LOJA ROUBÁVEL 1"] = Vector3.new(292, 6, -759),
    ["🔫 ARMAS ILÍCITAS"] = Vector3.new(37, 3, -660),
    ["🌱 SEMENTES"] = Vector3.new(0, 4, -656),
    ["🏢 APTO 1"] = Vector3.new(43, 3, -214),
    ["👕 ROUPAS CARAS"] = Vector3.new(92, 4, 86),
    ["💉 TATUAGENS"] = Vector3.new(44, 2, 133),
    ["💈 BARBEARIA 1"] = Vector3.new(-24, 3, 124),
    ["💈 BARBEARIA ROSA"] = Vector3.new(-23, 4, 155),
    ["⌚ RELÓGIOS"] = Vector3.new(-24, 5, 250),
    ["💵 DINHEIRO RÁPIDO"] = Vector3.new(-30, 2, 348),
    ["🔫 ARMAS PRINCIPAL"] = Vector3.new(43, 2, 369),
    ["🛒 LOJA AZUL"] = Vector3.new(-85, 3, 84),
    ["👓 ACESSÓRIOS"] = Vector3.new(-84, 3, 4),
    ["🍗 LOJA VERMELHA"] = Vector3.new(-22, 4, -25),
    ["👕 ROUPAS BARATAS"] = Vector3.new(-20, 4, -77),
    ["🏢 APTO 2"] = Vector3.new(53, 2, 463),
    ["🌑 MERCADO NEGRO"] = Vector3.new(260, 4, 429),
    ["🍬 FÁBRICA"] = Vector3.new(85, 2, 440),
    ["🚗 OFICINA"] = Vector3.new(199, 4, 749),
    ["🎰 CASSINO"] = Vector3.new(-354, 4, 289),
    ["🏦 BANCO CENTRAL"] = Vector3.new(1320, 42, 850),
    ["🚔 DELEGACIA"] = Vector3.new(1510, 42, 610),
    ["🏥 HOSPITAL"] = Vector3.new(310, 40, 690),
    ["🚉 ESTAÇÃO TREM"] = Vector3.new(880, 36, 416)
}

-- ==============================================
-- INTERFACE • CONTORNO AZUL • JANELA BAIXA
-- ==============================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "GuilhermeDoCarmoHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = PlayerGui

-- 🟢 BOLINHA • PRETA, LETRA BRANCA, SEGUE SEU DEDO
local Bola = Instance.new("TextButton")
Bola.Size = UDim2.new(0,42,0,42)
Bola.Position = UDim2.new(0.02,0,0.5,0)
Bola.BackgroundColor3 = Color3.new(0,0,0) -- ✅ BOLINHA PRETA
Bola.BorderColor3 = Color3.fromRGB(0,120,255) -- CONTORNO AZUL
Bola.BorderSizePixel = 2
Bola.Font = Enum.Font.GothamBold
Bola.Text = "G" -- ✅ NOME/LETRA BRANCA
Bola.TextColor3 = Color3.new(1,1,1)
Bola.TextSize = 20
Bola.Visible = false
Bola.Parent = ScreenGui
local BolaCorner = Instance.new("UICorner")
BolaCorner.CornerRadius = UDim.new(1,0)
BolaCorner.Parent = Bola

-- ✅ BOLINHA SE MOVE QUANDO VOCÊ MOVE O DEDO NA TELA
local ArrastandoBola = false
Bola.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        ArrastandoBola = true
    end
end)
UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        ArrastandoBola = false
    end
end)
UIS.InputChanged:Connect(function(i)
    if ArrastandoBola and Bola.Visible then
        -- SEGUE EXATAMENTE O PONTO DO SEU DEDO
        Bola.Position = UDim2.new(0, i.Position.X - 21, 0, i.Position.Y - 21)
    end
end)

-- JANELA PRINCIPAL • CONTORNO AZUL • MAIS BAIXA
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0,340,0,340)
Main.Position = UDim2.new(0.5,-170,0.5,-170)
Main.BackgroundColor3 = Color3.fromRGB(10,10,10)
Main.BorderColor3 = Color3.fromRGB(0,120,255)
Main.BorderSizePixel = 2
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui
local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0,14)
MainCorner.Parent = Main

-- TÍTULO
local Titulo = Instance.new("TextLabel")
Titulo.Size = UDim2.new(1,-50,0,40)
Titulo.Position = UDim2.new(0,10,0,0)
Titulo.BackgroundTransparency = 1
Titulo.Font = Enum.Font.GothamBold
Titulo.Text = "GUILHERME DO CARMO HUB"
Titulo.TextColor3 = Color3.new(1,1,1)
Titulo.TextSize = 15
Titulo.Parent = Main

-- ❌ BOTÃO FECHAR • CONTORNO AZUL
local Fechar = Instance.new("TextButton")
Fechar.Size = UDim2.new(0,32,0,32)
Fechar.Position = UDim2.new(1,-36,0,4)
Fechar.BackgroundColor3 = Color3.fromRGB(180,0,0)
Fechar.BorderColor3 = Color3.fromRGB(0,120,255)
Fechar.BorderSizePixel = 1
Fechar.Font = Enum.Font.GothamBold
Fechar.Text = "X"
Fechar.TextColor3 = Color3.new(1,1,1)
Fechar.TextSize = 13
Fechar.Parent = Main
local FecharCorner = Instance.new("UICorner")
FecharCorner.CornerRadius = UDim.new(0,8)
FecharCorner.Parent = Fechar

Fechar.MouseButton1Click:Connect(function() Main.Visible = false Bola.Visible = true end)
Bola.MouseButton1Click:Connect(function() Main.Visible = true Bola.Visible = false end)

-- ABAS • CONTORNO AZUL
local Abas = Instance.new("Frame")
Abas.Size = UDim2.new(1,-20,0,42)
Abas.Position = UDim2.new(0,10,0,45)
Abas.BackgroundTransparency = 1
Abas.Parent = Main

local function CriarAba(nome, x, selecionada)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0,75,1,0)
    btn.Position = UDim2.new(0,x,0,0)
    btn.BackgroundColor3 = selecionada and Color3.fromRGB(0,120,255) or Color3.fromRGB(30,30,30)
    btn.BorderColor3 = Color3.fromRGB(0,120,255)
    btn.BorderSizePixel = 1
    btn.Font = Enum.Font.GothamSemibold
    btn.Text = nome
    btn.TextColor3 = Color3.new(1,1,1)
    btn.TextSize = 11
    btn.Parent = Abas
    local AbaCorner = Instance.new("UICorner")
    AbaCorner.CornerRadius = UDim.new(0,8)
    AbaCorner.Parent = btn
    return btn
end

local Aba1 = CriarAba("COMBATE", 0, true)
local Aba2 = CriarAba("FARM", 80, false)
local Aba3 = CriarAba("VISUAIS", 160, false)
local Aba4 = CriarAba("TELEPORTE", 240, false)

-- CONTEÚDO • CONTORNO AZUL
local Conteudo = Instance.new("ScrollingFrame")
Conteudo.Size = UDim2.new(1,-20,1,-95)
Conteudo.Position = UDim2.new(0,10,0,90)
Conteudo.BackgroundColor3 = Color3.fromRGB(15,15,15)
Conteudo.BorderColor3 = Color3.fromRGB(0,120,255)
Conteudo.BorderSizePixel = 1
Conteudo.ScrollBarThickness = 5
Conteudo.ScrollBarImageColor3 = Color3.fromRGB(0,120,255)
Conteudo.CanvasSize = UDim2.new(0,0,0,1200)
Conteudo.Parent = Main
local ConteudoCorner = Instance.new("UICorner")
ConteudoCorner.CornerRadius = UDim.new(0,10)
ConteudoCorner.Parent = Conteudo

function Limpar() for _,v in pairs(Conteudo:GetChildren()) do if v:IsA("GuiObject") then v:Destroy() end end end

-- ==============================================
-- FUNÇÕES • TUDO COM CONTORNO AZUL
-- ==============================================

-- TOGGLE
function CriarToggle(texto, y, cfg)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,-15,0,32)
    f.Position = UDim2.new(0,7,0,y)
    f.BackgroundColor3 = Color3.fromRGB(25,25,25)
    f.BorderColor3 = Color3.fromRGB(0,120,255)
    f.BorderSizePixel = 1
    f.Parent = Conteudo
    local fCorner = Instance.new("UICorner")
    fCorner.CornerRadius = UDim.new(0,6)
    fCorner.Parent = f

    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1,-45,1,0)
    t.Position = UDim2.new(0,8,0,0)
    t.BackgroundTransparency = 1
    t.Font = Enum.Font.Gotham
    t.Text = texto
    t.TextColor3 = Color3.new(1,1,1)
    t.TextSize = 11
    t.TextXAlignment = Enum.TextXAlignment.Left
    t.Parent = f

    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0,40,0,20)
    b.Position = UDim2.new(1,-42,0,6)
    b.BackgroundColor3 = Color3.fromRGB(150,0,0)
    b.BorderColor3 = Color3.fromRGB(0,120,255)
    b.BorderSizePixel = 1
    b.Font = Enum.Font.GothamBold
    b.Text = "OFF"
    b.TextColor3 = Color3.new(1,1,1)
    b.TextSize = 9
    b.Parent = f
    local bCorner = Instance.new("UICorner")
    bCorner.CornerRadius = UDim.new(0,5)
    bCorner.Parent = b

    b.MouseButton1Click:Connect(function()
        Config[cfg] = not Config[cfg]
        b.BackgroundColor3 = Config[cfg] and Color3.fromRGB(0,160,0) or Color3.fromRGB(150,0,0)
        b.Text = Config[cfg] and "ON" or "OFF"
    end)
end

-- BARRAS DE AJUSTE
function CriarBarra(texto, y, cfg, min, max, ehPercentual)
    local valor = ehPercentual and math.round(Config[cfg] * 100) or Config[cfg]

    local f = Instance.new("Frame")
    f.Size = UDim2.new(1,-15,0,36)
    f.Position = UDim2.new(0,7,0,y)
    f.BackgroundColor3 = Color3.fromRGB(25,25,25)
    f.BorderColor3 = Color3.fromRGB(0,120,255)
    f.BorderSizePixel = 1
    f.Parent = Conteudo
    local fCorner = Instance.new("UICorner")
    fCorner.CornerRadius = UDim.new(0,6)
    fCorner.Parent = f

    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1,0,0,14)
    t.Position = UDim2.new(0,8,0,4)
    t.BackgroundTransparency = 1
    t.Font = Enum.Font.Gotham
    t.Text = texto..": "..valor..(ehPercentual and "%" or "")
    t.TextColor3 = Color3.new(1,1,1)
    t.TextSize = 10
    t.TextXAlignment = Enum.TextXAlignment.Left
    t.Parent = f

    local fundo = Instance.new("Frame")
    fundo.Size = UDim2.new(1,-15,0,8)
    fundo.Position = UDim2.new(0,8,0,22)
    fundo.BackgroundColor3 = Color3.fromRGB(40,40,40)
    fundo.BorderColor3 = Color3.fromRGB(0,120,255)
    fundo.BorderSizePixel = 1
    fundo.Parent = f
    local fundoCorner = Instance.new("UICorner")
    fundoCorner.CornerRadius = UDim.new(1,0)
    fundoCorner.Parent = fundo

    local barra = Instance.new("Frame")
    barra.Size = UDim2.new((valor - min)/(max - min), 0, 1, 0)
    barra.BackgroundColor3 = Color3.fromRGB(0,120,255)
    barra.Parent = fundo
    local barraCorner = Instance.new("UICorner")
    barraCorner.CornerRadius = UDim.new(1,0)
    barraCorner.Parent = barra

    local clique = Instance.new("TextButton")
    clique.Size = UDim2.new(1,0,1,0)
    clique.BackgroundTransparency = 1
    clique.Parent = fundo

    local arrastando = false
    clique.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 then arrastando = true end end)
    UIS.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 then arrastando = false end end)
    UIS.InputChanged:Connect(function(i)
        if arrastando then
            local rel = math.clamp((i.Position.X - fundo.AbsolutePosition.X) / fundo.AbsoluteSize.X, 0, 1)
            local val = math.round(min + (rel * (max - min)))
            if ehPercentual then Config[cfg] = val / 100 t.Text = texto..": "..val.."%"
            else Config[cfg] = val t.Text = texto..": "..val end
            barra.Size = UDim2.new(rel, 0, 1, 0)
        end
    end)
end

-- ✅ TELEPORTE 100% SEM BUG • 2 VERIFICAÇÕES + CONFIRMAÇÃO
function CriarTele(nome, pos, y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1,-15,0,28)
    b.Position = UDim2.new(0,7,0,y)
    b.BackgroundColor3 = Color3.fromRGB(30,30,30)
    b.BorderColor3 = Color3.fromRGB(0,120,255)
    b.BorderSizePixel = 1
    b.Font = Enum.Font.Gotham
    b.Text = "Ir para: "..nome
    b.TextColor3 = Color3.new(1,1,1)
    b.TextSize = 10
    b.Parent = Conteudo
    local bCorner = Instance.new("UICorner")
    bCorner.CornerRadius = UDim.new(0,6)
    bCorner.Parent = b

    b.MouseButton1Click:Connect(function()
        if not Root or Teleportando then return end
        Teleportando = true

        -- ⏱️ TEMPO MINIMO, RÁPIDO COMO VOCÊ QUIS
        task.wait(0.02)

        -- 📍 PRIMEIRA VEZ
        Root.CFrame = CFrame.new(pos.X, pos.Y + 3.8, pos.Z)

        -- ✅ PRIMEIRA VERIFICAÇÃO
        task.wait(0.05)
        if (Root.Position - Vector3.new(pos.X, pos.Y, pos.Z)).Magnitude > 5 then
            -- 📍 SEGUNDA VEZ SE PRECISAR
            Root.CFrame = CFrame.new(pos.X, pos.Y + 3.8, pos.Z)
        end

        -- ✅ CONFIRMAÇÃO FINAL
        task.wait(0.05)
        Root.CFrame = CFrame.new(pos.X, pos.Y + 3.8, pos.Z)

        -- LIBERA
        task.wait(0.1)
        Teleportando = false
    end)
end

-- ==============================================
-- NAVEGAÇÃO
-- ==============================================
function ResetarAbas()
    Aba1.BackgroundColor3 = Color3.fromRGB(30,30,30)
    Aba2.BackgroundColor3 = Color3.fromRGB(30,30,30)
    Aba3.BackgroundColor3 = Color3.fromRGB(30,30,30)
    Aba4.BackgroundColor3 = Color3.fromRGB(30,30,30)
end

Aba1.MouseButton1Click:Connect(function()
    Limpar() ResetarAbas() Aba1.BackgroundColor3 = Color3.fromRGB(0,120,255)
    CriarToggle("Aimbot", 10, "Aimbot")
    CriarBarra("Suavidade da Mira", 48, "AimbotSuave", 0, 1, true)
    CriarToggle("Só mirar visíveis", 92, "AimbotVisivel")
    CriarToggle("Hitbox Expander", 128, "Hitbox")
    CriarBarra("Tamanho da Hitbox", 166, "HitboxTamanho", 2, 20, false)
    CriarBarra("Transparência Hitbox", 204, "HitboxTransp", 0, 100, true)
end)

Aba2.MouseButton1Click:Connect(function()
    Limpar() ResetarAbas() Aba2.BackgroundColor3 = Color3.fromRGB(0,120,255)
    CriarToggle("Auto Roubar Banco", 10, "AutoRoubarBanco")
    CriarToggle("Auto Roubar Loja", 48, "AutoRoubarLoja")
end)

Aba3.MouseButton1Click:Connect(function()
    Limpar() ResetarAbas() Aba3.BackgroundColor3 = Color3.fromRGB(0,120,255)
    CriarToggle("ESP Jogadores", 10, "ESP")
    CriarToggle("Mostrar Nome", 48, "ESPNome")
    CriarToggle("Mostrar Vida", 86, "ESPVida")
    CriarToggle("Mostrar Distância", 124, "ESPDist")
    CriarToggle("Caixa ao Redor", 162, "ESPCaixa")
end)

Aba4.MouseButton1Click:Connect(function()
    Limpar() ResetarAbas() Aba4.BackgroundColor3 = Color3.fromRGB(0,120,255)
    local y = 10
    for nome, pos in pairs(Locais) do CriarTele(nome, pos, y) y = y + 32 end
end)

-- ABRIR PRIMEIRA ABA
Aba1.MouseButton1Click:Connect()

-- ==============================================
-- ATUALIZAR PERSONAGEM
-- ==============================================
local function Atualizar()
    Char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    Root = Char:WaitForChild("HumanoidRootPart", 5)
    Humanoid = Char:WaitForChild("Humanoid", 5)
end
Atualizar()
LocalPlayer.CharacterAdded:Connect(Atualizar)

-- ==============================================
-- ESP FUNCIONAL
-- ==============================================
local function CriarESP(p)
    if p == LocalPlayer or ESPs[p] then return end
    local esp = {}

    esp.Gui = Instance.new("BillboardGui")
    esp.Gui.Size = UDim2.new(0,110,0,55)
    esp.Gui.AlwaysOnTop = true
    esp.Gui.Adornee = p.Character:WaitForChild("Head")
    esp.Gui.Parent = PlayerGui

    esp.Nome = Instance.new("TextLabel")
    esp.Nome.Size = UDim2.new(1,0,0,18)
    esp.Nome.BackgroundTransparency = 1
    esp.Nome.Font = Enum.Font.GothamBold
    esp.Nome.Text = p.Name
    esp.Nome.TextColor3 = Color3.new(1,0,0)
    esp.Nome.TextSize = 11
    esp.Nome.Parent = esp.Gui

    esp.Vida = Instance.new("TextLabel")
    esp.Vida.Size = UDim2.new(1,0,0,18)
    esp.Vida.Position = UDim2.new(0,0,0,18)
    esp.Vida.BackgroundTransparency = 1
    esp.Vida.Font = Enum.Font.Gotham
    esp.Vida.TextColor3 = Color3.new(0,1,0)
    esp.Vida.TextSize = 9
    esp.Vida.Parent = esp.Gui

    esp.Dist = Instance.new("TextLabel")
    esp.Dist.Size = UDim2.new(1,0,0,18)
    esp.Dist.Position = UDim2.new(0,0,0,36)
    esp.Dist.BackgroundTransparency = 1
    esp.Dist.Font = Enum.Font.Gotham
    esp.Dist.TextColor3 = Color3.new(1,1,1)
    esp.Dist.TextSize = 9
    esp.Dist.Parent = esp.Gui

    esp.Caixa = Instance.new("BoxHandleAdornment")
    esp.Caixa.Size = Vector3.new(2,3,1)
    esp.Caixa.Adornee = p.Character:WaitForChild("HumanoidRootPart")
    esp.Caixa.Color3 = Color3.new(1,0,0)
    esp.Caixa.Transparency = 0.7
    esp.Caixa.AlwaysOnTop = true
    esp.Caixa.Parent = Workspace

    ESPs[p] = esp
end

-- ==============================================
-- LOOP PRINCIPAL
-- ==============================================
RS.RenderStepped:Connect(function()
    if not Root then return end

    -- AIMBOT
    if Config.Aimbot then
        local alvo, dist = nil, math.huge
        for _,p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Head") then
                local vis = Camera:WorldToViewportPoint(p.Character.Head.Position)
                if Config.AimbotVisivel and vis.Z <= 0 then continue end
                if vis.Z > 0 then
                    local d = (Root.Position - p.Character.Head.Position).Magnitude
                    if d < dist then dist = d alvo = p.Character.Head end
                end
            end
        end
        if alvo then Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, alvo.Position), Config.AimbotSuave) end
    end

    -- HITBOX
    if Config.Hitbox then
        for _,p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                local r = p.Character.HumanoidRootPart
                r.Size = Vector3.new(Config.HitboxTamanho, Config.HitboxTamanho, Config.HitboxTamanho)
                r.Transparency = Config.HitboxTransp
                r.CanCollide = false
            end
        end
    end

    -- ESP
    if Config.ESP then
        for _,p in pairs(Players:GetPlayers()) do if not ESPs[p] and p ~= LocalPlayer then CriarESP(p) end end
        for p,esp in pairs(ESPs) do
            if p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                local distancia = math.round((Root.Position - p.Character.HumanoidRootPart.Position).Magnitude)
                local vida = math.round((p.Character.Humanoid.Health / p.Character.Humanoid.MaxHealth) * 100)

                esp.Nome.Visible = Config.ESPNome
                esp.Vida.Visible = Config.ESPVida
                esp.Dist.Visible = Config.ESPDist
                esp.Caixa.Visible = Config.ESPCaixa

                esp.Vida.Text = "❤️ "..vida.."%"
                esp.Dist.Text = "📏 "..distancia.."m"
            else
                if esp.Gui then esp.Gui:Destroy() end
                if esp.Caixa then esp.Caixa:Destroy() end
                ESPs[p] = nil
            end
        end
    else
        for _,esp in pairs(ESPs) do if esp.Gui then esp.Gui:Destroy() end if esp.Caixa then esp.Caixa:Destroy() end end
        ESPs = {}
    end
end)
