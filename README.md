
-- =========================================
-- UI CLEANUP: XÓA GIAO DIỆN CŨ KHI RUN LẠI
-- =========================================
-- XÓA BẢNG ĐIỀU KHIỂN CŨ
local CoreGui = game:GetService("CoreGui")
local PlayerGui = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

local function RemoveOldControlUI()
    for _, root in ipairs({CoreGui, PlayerGui}) do
        for _, obj in ipairs(root:GetDescendants()) do
            if obj:IsA("TextLabel") or obj:IsA("TextButton") then
                if obj.Text:find("Universal Armless Tool", 1, true) then
                    local gui = obj
                    while gui and not gui:IsA("ScreenGui") do
                        gui = gui.Parent
                    end

                    if gui then
                        gui:Destroy()
                        print("[UI] Đã xóa bảng điều khiển cũ")
                    end
                end
            end
        end
    end
end

RemoveOldControlUI()
task.wait(0.3)
-- =========================================
-- TIẾP TỤC KHỞI TẠO MACLIB Ở ĐÂY
-- =========================================

local MacLib = loadstring(game:HttpGet("https://github.com/biggaboy212/Maclib/releases/latest/download/maclib.txt"))()
local oldGuiSnapshot = GetGuiSnapshot()
local Window = MacLib:Window({
	Title = "Universal Armless Tool",
	Subtitle = "Copy by Kaltaris.",
	Size = UDim2.fromOffset(868, 650),
	DragStyle = 1,
	DisabledWindowControls = {},
	ShowUserInfo = true,
	Keybind = Enum.KeyCode.RightControl,
	AcrylicBlur = true,
})
-----------------------------------------------------------------
task.wait(0.5)

for _, root in ipairs({CoreGui, PlayerGui}) do
    for _, obj in ipairs(root:GetChildren()) do
        if obj:IsA("ScreenGui") and not oldGuiSnapshot[obj] then
            env.OldMacLibUI = obj
        end
    end
end
-------------------------------------------------------------------------
local globalSettings = {
	UIBlurToggle = Window:GlobalSetting({
		Name = "Làm mờ giao diện người dùng",
		Default = Window:GetAcrylicBlurState(),
		Callback = function(bool)
			Window:SetAcrylicBlurState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Bật" or "Tắt") .. " Làm mờ giao diện người dùng",
				Lifetime = 5
			})
		end,
	}),
	NotificationToggler = Window:GlobalSetting({
		Name = "Thông báo",
		Default = Window:GetNotificationsState(),
		Callback = function(bool)
			Window:SetNotificationsState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Bật" or "Tắt") .. " Thông báo",
				Lifetime = 5
			})
		end,
	}),
	ShowUserInfo = Window:GlobalSetting({
		Name = "Hiển thị thông tin người dùng",
		Default = Window:GetUserInfoState(),
		Callback = function(bool)
			Window:SetUserInfoState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Đang hiển thị" or "Đã che lại") .. " Hiển thị thông tin người dùng",
				Lifetime = 5
			})
		end,
	})
}

local tabGroups = {
	TabGroup1 = Window:TabGroup()
}

local tabs = {
	Esp = tabGroups.TabGroup1:Tab({ Name = "MainUsing", Image = "rbxassetid://84727577248856" }),
	Settings = tabGroups.TabGroup1:Tab({ Name = "Cài đặt", Image = "rbxassetid://75791170485208" })
}

local sections = {
	EspSection1 = tabs.Esp:Section({ Side = "Left" }),
	Esp2Section1 = tabs.Esp:Section({ Side = "Right" }),
  SettingsSection1 = tabs.Settings:Section({ Side = "Left" }),
}

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")

-- Config rieng cho Speed Tool va Jump Tool (khong phu thuoc MacLib)
local CONFIG_FILE = "arm_config.json"

local function LoadConfig()
    local data = { speedValue = 300, jumpValue = 50, dashAttributeValue = 100, dashAttributeEnabled = false }

    if type(isfile) == "function" and type(readfile) == "function" then
        local exists = false
        pcall(function()
            exists = isfile(CONFIG_FILE)
        end)

        if exists then
            local success, result = pcall(function()
                return HttpService:JSONDecode(readfile(CONFIG_FILE))
            end)

            if success and type(result) == "table" then
                data.speedValue = tonumber(result.speedValue) or data.speedValue
                data.jumpValue = tonumber(result.jumpValue) or data.jumpValue
                data.dashAttributeValue = tonumber(result.dashAttributeValue) or data.dashAttributeValue
                if type(result.dashAttributeEnabled) == "boolean" then
                    data.dashAttributeEnabled = result.dashAttributeEnabled
                end
            end
        end
    end

    data.speedValue = math.clamp(data.speedValue, 50, 7000)
    data.jumpValue = math.clamp(data.jumpValue, 50, 500)
    data.dashAttributeValue = math.clamp(data.dashAttributeValue, 1, 500)
    return data.speedValue, data.jumpValue, data.dashAttributeValue, data.dashAttributeEnabled
end

local speedValue, jumpValue, dashAttributeValue, dashAttributeEnabled = LoadConfig()
local saveToken = 0

local function SaveConfig()
    if type(writefile) ~= "function" then
        warn("Executor khong ho tro writefile; khong the luu arm_config.json")
        return
    end

    saveToken = saveToken + 1
    local currentToken = saveToken

    task.delay(0.25, function()
        if currentToken ~= saveToken then return end

        local data = {
            speedValue = speedValue,
            jumpValue = jumpValue,
            dashAttributeValue = dashAttributeValue,
            dashAttributeEnabled = dashAttributeEnabled
        }

        local success, err = pcall(function()
            writefile(CONFIG_FILE, HttpService:JSONEncode(data))
        end)

        if not success then
            warn("Khong the luu config:", err)
        end
    end)
end

-- Tao file config lan dau neu chua co
if type(isfile) ~= "function" or not isfile(CONFIG_FILE) then
    SaveConfig()
end
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer
local player = Players.LocalPlayer
local VirtualUser = game:GetService("VirtualUser")

-----------------------------------------------------------------------------------------------------------------------------------
sections.Esp2Section1:Header({
	Name = "ESP Tên Người Chơi"
})

local ShowNamesEnabled = true
local NameSize = 14
local TeamCheckEnabled = false
local NameColor = Color3.fromRGB(255, 255, 255)
local SelectedFont = Enum.Font.SourceSansBold
local YOffset = 3 -- Giá trị dương để hiển thị trên đầu

local fontOptions = {
    "SourceSans",
    "SourceSansBold",
    "SourceSansLight",
    "SourceSansItalic",
    "Highway",
    "Arcade",
    "Arial",
    "ArialBold",
    "Bodoni",
    "Cartoon",
    "Code",
    "Creepster",
    "DenkOne",
    "Fantasy",
    "Garamond",
    "Gotham",
    "GothamBlack",
    "GothamBold",
    "GothamMedium",
    "GrenzeGotisch",
    "IndieFlower",
    "JosefinSans",
    "Kalam",
    "Legacy",
    "LuckiestGuy",
    "Merriweather",
    "Michroma",
    "Nunito",
    "Oswald",
    "PatrickHand",
    "PermanentMarker",
    "Roboto",
    "RobotoCondensed",
    "RobotoMono",
    "Salvador",
    "Sarpanch",
    "SpecialElite",
    "TitilliumWeb",
    "Ubuntu"
}

local function getFontEnum(fontName)
    return Enum.Font[fontName]
end

local function isEnemyPlayer(player)
    if not TeamCheckEnabled then return true end
    if not game.Players.LocalPlayer.Team then return true end 
    if not player.Team then return true end
    return player.Team ~= game.Players.LocalPlayer.Team
end

local function UpdateCustomName(player)
    local function updateForCharacter(character)
        if character then
            local humanoid = character:WaitForChild("Humanoid")
            if humanoid then
                humanoid.DisplayDistanceType = ShowNamesEnabled and Enum.HumanoidDisplayDistanceType.None or Enum.HumanoidDisplayDistanceType.Viewer
            end
            
            local head = character:WaitForChild("Head")
            if head then
                local nameGui = head:FindFirstChild("NameGui") or Instance.new("BillboardGui")
                nameGui.Name = "NameGui"
                nameGui.AlwaysOnTop = true
                nameGui.Size = UDim2.new(0, 100, 0, 40)
                nameGui.StudsOffset = Vector3.new(0, YOffset, 0) -- Đã bỏ dấu trừ để hiển thị trên đầu
                nameGui.Parent = head

                local nameLabel = nameGui:FindFirstChild("NameLabel") or Instance.new("TextLabel")
                nameLabel.Name = "NameLabel"
                nameLabel.Size = UDim2.new(1, 0, 1, 0)
                nameLabel.BackgroundTransparency = 1
                nameLabel.TextColor3 = TeamCheckEnabled and player.TeamColor.Color or NameColor
                nameLabel.TextStrokeTransparency = 0
                nameLabel.TextSize = NameSize
                nameLabel.Font = SelectedFont
                nameLabel.Parent = nameGui

                if ShowNamesEnabled and isEnemyPlayer(player) then
                    nameGui.Enabled = true
                    nameLabel.Text = player.Name
                else
                    nameGui.Enabled = false
                end
            end
        end
    end

    if player.Character then
        updateForCharacter(player.Character)
    end

    player.CharacterAdded:Connect(updateForCharacter)
end

local function PlayerAdded(player)
    if player ~= game.Players.LocalPlayer then
        UpdateCustomName(player)
        player:GetPropertyChangedSignal("Team"):Connect(function()
            UpdateCustomName(player)
        end)
    end
end

-- Kết nối các sự kiện
game.Players.PlayerAdded:Connect(PlayerAdded)

-- Xử lý người chơi hiện có
for _, player in ipairs(game.Players:GetPlayers()) do
    PlayerAdded(player)
end

-- Tạo hàm để thay đổi YOffset
local function SetYOffset(value)
    YOffset = value
    -- Cập nhật lại tất cả ESP hiện có
    for _, player in ipairs(game.Players:GetPlayers()) do
        if player ~= game.Players.LocalPlayer then
            UpdateCustomName(player)
        end
    end
end


-- Toggle hiển thị tên
sections.Esp2Section1:Toggle({
    Name = "Hiện Tên",
    Default = true,
    Callback = function(value)
        ShowNamesEnabled = value
        if value then
            for _, player in pairs(game.Players:GetPlayers()) do
                if player ~= game.Players.LocalPlayer then
                    UpdateCustomName(player)
                end
            end
        end
        
        game.Players.PlayerAdded:Connect(PlayerAdded)

        for _, player in pairs(game.Players:GetPlayers()) do
            if player ~= game.Players.LocalPlayer then
                PlayerAdded(player)
            end
        end
    end,
}, "ShowNames")

-- Toggle kiểm tra đồng đội
sections.Esp2Section1:Toggle({
    Name = "Team Check",
    Default = false,
    Callback = function(value)
        TeamCheckEnabled = value
        for _, player in pairs(game.Players:GetPlayers()) do
            if player ~= game.Players.LocalPlayer then
                UpdateCustomName(player)
            end
        end
    end,
}, "TeamCheck")

-- Slider kích thước tên
sections.Esp2Section1:Slider({
    Name = "Kích thước tên",
    Default = 14,
    Minimum = 1,
    Maximum = 100,
    DisplayMethod = "Value", -- Hiển thị giá trị số
    Precision = 0,
    Callback = function(value)
        NameSize = value
        for _, player in pairs(game.Players:GetPlayers()) do
            if player ~= game.Players.LocalPlayer and player.Character then
                local head = player.Character:FindFirstChild("Head")
                if head then
                    local nameGui = head:FindFirstChild("NameGui")
                    if nameGui then
                        local nameLabel = nameGui:FindFirstChild("NameLabel")
                        if nameLabel then
                            nameLabel.TextSize = value
                        end
                    end
                end
            end
        end
    end
}, "NameSize")

-- Colorpicker cho màu tên
sections.Esp2Section1:Colorpicker({
    Name = "Màu tên",
    Default = Color3.fromRGB(255, 255, 255),
    Callback = function(color)
        NameColor = color
        for _, player in pairs(game.Players:GetPlayers()) do
            if player ~= game.Players.LocalPlayer and player.Character then
                local head = player.Character:FindFirstChild("Head")
                if head then
                    local nameGui = head:FindFirstChild("NameGui")
                    if nameGui then
                        local nameLabel = nameGui:FindFirstChild("NameLabel")
                        if nameLabel and not TeamCheckEnabled then
                            nameLabel.TextColor3 = color
                        end
                    end
                end
            end
        end
    end,
}, "NameColor")

sections.Esp2Section1:Dropdown({
    Name = "Phông chữ",
    Multi = false,
    Required = true,
    Options = fontOptions,
    Default = "SourceSansBold",
    Callback = function(fontName)
        SelectedFont = getFontEnum(fontName)
        for _, player in pairs(game.Players:GetPlayers()) do
            if player ~= game.Players.LocalPlayer and player.Character then
                local head = player.Character:FindFirstChild("Head")
                if head then
                    local nameGui = head:FindFirstChild("NameGui")
                    if nameGui then
                        local nameLabel = nameGui:FindFirstChild("NameLabel")
                        if nameLabel then
                            nameLabel.Font = SelectedFont
                        end
                    end
                end
            end
        end
    end,
}, "NameFont")

-----------------------------------------
sections.Esp2Section1:Header({
	Name = "ESP Thanh Máu Và %"
})

local ESP = {
    Enabled = false,
    TeamCheck = false,
    YOffset = -5 -- Thêm YOffset âm để ESP hiển thị phía trên đầu
}
local espConnections = {}

sections.Esp2Section1:Toggle({
    Name = "Hiện Máu",
    Default = false,
    Callback = function(value)
        ESP.Enabled = value
        
        -- Cleanup function để xóa toàn bộ ESP
        local function cleanupESP()
            for _, esp in ipairs(espConnections) do
                if esp.container then esp.container:Remove() end
                if esp.healthBar then esp.healthBar:Remove() end
                if esp.glowEffect then esp.glowEffect:Remove() end
                if esp.healthText then esp.healthText:Remove() end
                if esp.connection then esp.connection:Disconnect() end
                
                -- Set tất cả các đối tượng về nil
                esp.container = nil
                esp.healthBar = nil
                esp.glowEffect = nil
                esp.healthText = nil
                esp.connection = nil
            end
            table.clear(espConnections)
        end

        if not value then
            cleanupESP()
            return
        end

        local function CreateESP(player)
            if player == game.Players.LocalPlayer then return end

            local function IsTeammate()
                if not ESP.TeamCheck then return false end
                return player.Team == game.Players.LocalPlayer.Team
            end

            local container = Drawing.new("Square")
            container.Thickness = 1
            container.Filled = true
            container.Transparency = 0.8
            container.Color = Color3.fromRGB(25, 25, 25)
            container.Visible = false

            local healthBar = Drawing.new("Square")
            healthBar.Thickness = 1
            healthBar.Filled = true
            healthBar.Transparency = 1
            healthBar.Color = Color3.fromRGB(0, 255, 200)
            healthBar.Visible = false

            local glowEffect = Drawing.new("Square")
            glowEffect.Thickness = 1
            glowEffect.Filled = true
            glowEffect.Transparency = 0.4
            glowEffect.Color = Color3.fromRGB(0, 255, 200)
            glowEffect.Visible = false

            local healthText = Drawing.new("Text")
            healthText.Center = false
            healthText.Outline = true
            healthText.Color = Color3.fromRGB(255, 255, 255)
            healthText.Font = 3
            healthText.Size = 12
            healthText.Visible = false

            local previousHealth = 100
            local isAnimating = false
            local flashDuration = 0
            local originalTransparency = healthBar.Transparency

            local function AnimateHealthChange()
                if isAnimating then return end
                isAnimating = true
                flashDuration = 0

                local connection = game:GetService("RunService").RenderStepped:Connect(function(delta)
                    if not isAnimating or not ESP.Enabled then 
                        isAnimating = false
                        connection:Disconnect()
                        return 
                    end
                    
                    flashDuration = flashDuration + delta
                    if flashDuration >= 0.5 then
                        isAnimating = false
                        healthBar.Transparency = originalTransparency
                        glowEffect.Transparency = 0.4
                        healthText.Transparency = 1
                        connection:Disconnect()
                        return
                    end

                    local wave = math.abs(math.sin(flashDuration * 30))
                    healthBar.Transparency = originalTransparency * (0.5 + 0.5 * wave)
                    glowEffect.Transparency = 0.4 * (0.5 + 0.5 * wave)
                    healthText.Transparency = 1 * (0.5 + 0.5 * wave)
                    
                    local shake = math.random(-1, 1)
                    healthBar.Position = healthBar.Position + Vector2.new(shake, shake)
                    glowEffect.Position = glowEffect.Position + Vector2.new(shake, shake)
                    healthText.Position = healthText.Position + Vector2.new(shake, shake)
                end)
            end

            local function UpdateESP()
                if not ESP.Enabled then
                    container.Visible = false
                    healthBar.Visible = false
                    glowEffect.Visible = false
                    healthText.Visible = false
                    return
                end
                
                if IsTeammate() then
                    container.Visible = false
                    healthBar.Visible = false
                    glowEffect.Visible = false
                    healthText.Visible = false
                    return
                end
                
                local character = player.Character
                if not character or not character:FindFirstChild("Humanoid") or not character:FindFirstChild("HumanoidRootPart") or not character:FindFirstChild("Head") then
                    container.Visible = false
                    healthBar.Visible = false
                    glowEffect.Visible = false
                    healthText.Visible = false
                    return
                end

                local humanoid = character.Humanoid
                local head = character.Head

                local verticalOffset = 2.5
                local headPos = head.Position + Vector3.new(0, ESP.YOffset, 0) -- Sử dụng ESP.YOffset
    local headVec, onScreen = workspace.CurrentCamera:WorldToViewportPoint(headPos)
                
                if not onScreen then
                    container.Visible = false
                    healthBar.Visible = false
                    glowEffect.Visible = false
                    healthText.Visible = false
                    return
                end

                local barWidth = 65
                local barHeight = 6
                local padding = 2
                local health = humanoid.Health / humanoid.MaxHealth
                local healthPercent = math.floor(health * 100)

                if healthPercent < previousHealth then
                    AnimateHealthChange()
                end
                previousHealth = healthPercent

                local containerPos = Vector2.new(headVec.X - barWidth/2, headVec.Y - barHeight/2)
                
                container.Size = Vector2.new(barWidth, barHeight)
                container.Position = containerPos
                container.Visible = true

                local targetWidth = (barWidth - padding * 2) * health
                local currentWidth = healthBar.Size.X or 0
                healthBar.Size = Vector2.new(
                    currentWidth + (targetWidth - currentWidth) * 0.1,
                    barHeight - padding * 2
                )
                healthBar.Position = Vector2.new(containerPos.X + padding, containerPos.Y + padding)
                healthBar.Visible = true

                glowEffect.Size = Vector2.new(healthBar.Size.X, 2)
                glowEffect.Position = Vector2.new(containerPos.X + padding, containerPos.Y)
                glowEffect.Visible = true

                local textVerticalOffset = 15
                healthText.Text = healthPercent .. "%"
                healthText.Position = Vector2.new(
                    containerPos.X - 2,
                    containerPos.Y - textVerticalOffset
                )
                healthText.Visible = true
            end

            local renderConnection = game:GetService("RunService").RenderStepped:Connect(function()
                if not ESP.Enabled then 
                    container.Visible = false
                    healthBar.Visible = false
                    glowEffect.Visible = false
                    healthText.Visible = false
                    return 
                end
                
                if player.Parent == game:GetService("Players") then
                    UpdateESP()
                else
                    container:Remove()
                    healthBar:Remove()
                    glowEffect:Remove()
                    healthText:Remove()
                    renderConnection:Disconnect()
                end
            end)

            table.insert(espConnections, {
                container = container,
                healthBar = healthBar,
                glowEffect = glowEffect,
                healthText = healthText,
                connection = renderConnection
            })
        end

        -- Tạo ESP cho người chơi hiện tại
        for _, player in pairs(game:GetService("Players"):GetPlayers()) do
            if player ~= game.Players.LocalPlayer then
                CreateESP(player)
            end
        end

        -- Theo dõi người chơi mới
        game:GetService("Players").PlayerAdded:Connect(function(player)
            if player ~= game.Players.LocalPlayer then
                CreateESP(player)
            end
        end)
    end
})


sections.Esp2Section1:Toggle({
    Name = "Team Check", 
    Default = false,
    Callback = function(value)
        ESP.TeamCheck = value
    end
})

------------------------------------------------------------------------------------------------------------------------------------------------------------------
sections.EspSection1:Header({
	Name = "Speed Tool"
})
-- Phiên bản bypass anti-cheat cơ bản
local speedEnabled = true

-- Bypass basic anti-cheat
local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(...)
    local args = {...}
    local method = getnamecallmethod()
    
    if method == "FireServer" or method == "InvokeServer" then
        -- Chặn các remote events liên quan đến speed/movement
        if args[1] == "WalkSpeed" or args[1] == "Speed" or args[1] == "CheckSpeed" then
            return
        end
    end
    return old(...)
end)
setreadonly(mt, true)

-- Sử dụng CFrame movement thay vì WalkSpeed
local function speedBypass()
    if speedEnabled and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        local humanoidRootPart = player.Character.HumanoidRootPart
        local moveDirection = player.Character.Humanoid.MoveDirection
        
        if moveDirection.Magnitude > 0 then
            -- Tăng hệ số chia để giảm độ nhạy của tốc độ cao
            humanoidRootPart.CFrame = humanoidRootPart.CFrame + moveDirection * (speedValue/1000)
        end
    end
end

RunService.Heartbeat:Connect(speedBypass)

sections.EspSection1:Toggle({
    Name = "Speed Hack",
    Default = true,
    Callback = function(value)
        speedEnabled = value
        Window:Notify({
            Title = "Speed Bypass",
            Content = value and "Enabled" or "Disabled"
        })
    end
}, "SpeedToggle")

sections.EspSection1:Slider({
    Name = "Tốc Độ Speed",
    Default = speedValue,
    Minimum = 50,
    Maximum = 5000, -- Đã tăng maximum lên 5000
    DisplayMethod = "Value",
    Precision = 0,
    Callback = function(Value)
        speedValue = math.clamp(tonumber(Value) or speedValue, 50, 5000)
        SaveConfig()
    end
}, "SpeedSlider")

------------------------------------------------------------------------------------------------------------------------------
local jumpEnabled = true
local defaultJump = 50
local currentMode = "JumpPower"

-- Basic anti-cheat bypass
local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(...)
    local args = {...}
    local method = getnamecallmethod()
    if method == "FireServer" or method == "InvokeServer" then
        if args[1] == "JumpPower" or args[1] == "JP" or args[1] == "JumpHeight" then
            return
        end
    end
    return old(...)
end)
setreadonly(mt, true)

-- Function để set jump value dựa theo mode
local function setJumpValue(humanoid, value)
    if currentMode == "JumpPower" then
        humanoid.JumpPower = value
        humanoid.UseJumpPower = true
    else
        humanoid.JumpHeight = value/2.5
    end
end

----------------------------------------------------------------------------------------------------------------------------
sections.EspSection1:Paragraph({
	Header = "Jump Tool",
	Body = "Kết Hợp Nhảy Cao Và Nhảy Liên Tục"
})

sections.EspSection1:Toggle({
    Name = "Nhảy Cao",
    Default = true,
    Callback = function(value)
        jumpEnabled = value
        if value then
            if player.Character and player.Character:FindFirstChild("Humanoid") then
                setJumpValue(player.Character.Humanoid, jumpValue)
            end
            Window:Notify({
                Title = "Jump Changer",
                Content = "Enabled"
            })
        else
            if player.Character and player.Character:FindFirstChild("Humanoid") then
                setJumpValue(player.Character.Humanoid, defaultJump)
            end
            Window:Notify({
                Title = "Jump Changer",
                Content = "Disabled"
            })
        end
    end
}, "JumpToggle")

sections.EspSection1:Slider({
    Name = "Sức Nhảy",
    Default = jumpValue,
    Minimum = 50,
    Maximum = 500, -- Tăng maximum lên 500
    DisplayMethod = "Value",
    Precision = 0,
    Callback = function(Value)
        jumpValue = math.clamp(tonumber(Value) or jumpValue, 50, 500)
        SaveConfig()
        if jumpEnabled then
            if player.Character and player.Character:FindFirstChild("Humanoid") then
                setJumpValue(player.Character.Humanoid, Value)
            end
        end
    end
}, "JumpSlider")

-- Handle character respawn
player.CharacterAdded:Connect(function(character)
    local humanoid = character:WaitForChild("Humanoid")
    if jumpEnabled then
        setJumpValue(humanoid, jumpValue)
    end
end)

sections.EspSection1:Dropdown({
    Name = "Mode Nhảy",
    Multi = false,
    Required = true,
    Options = {"JumpPower", "JumpHeight"},
    Default = 1,
    Callback = function(Value)
        currentMode = Value
        if jumpEnabled and player.Character and player.Character:FindFirstChild("Humanoid") then
            setJumpValue(player.Character.Humanoid, jumpValue)
        end
        Window:Notify({
            Title = "Jump Mode",
            Content = "Changed to " .. Value
        })
    end
}, "JumpModeDropdown")

--------------------------------------------------------------------------------------------------------------------------------

local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(...)
    local args = {...}
    local method = getnamecallmethod()

    if method == "FireServer" or method == "InvokeServer" then
        if args[1] == "Dash"
        or args[1] == "DashDistance"
        or args[1] == "DashSpeed"
        or args[1] == "DashEfficiency"
        or args[1] == "DASH" then
            return
        end
    end
    return old(...)
end)
setreadonly(mt, true)

-- DASH ATTRIBUTE: dieu chinh 3 attribute tren client character
sections.EspSection1:Header({
    Name = "Dash Tool"
})

local dashAttributeNames = {
    "DashLength",
    "DashLengthGround",
    "DashLengthAir"
}
local originalDashAttributes = {}
local attributeCharacter = nil

local function getDashAttributeCharacter()
    local characters = workspace:FindFirstChild("Characters")
    if not characters then return nil end
    return characters:FindFirstChild(player.Name)
end

local function captureOriginalDashAttributes(character)
    if not character then return end
    originalDashAttributes = {}
    for _, attributeName in ipairs(dashAttributeNames) do
        originalDashAttributes[attributeName] = character:GetAttribute(attributeName)
    end
    attributeCharacter = character
end

local function applyDashAttributes()
    local character = getDashAttributeCharacter()
    if not character then
        warn("Dash Attribute: khong tim thay workspace.Characters/" .. player.Name)
        return
    end

    if attributeCharacter ~= character then
        captureOriginalDashAttributes(character)
    end

    local value = math.clamp(math.floor(tonumber(dashAttributeValue) or 100), 1, 500)
    for _, attributeName in ipairs(dashAttributeNames) do
        character:SetAttribute(attributeName, value)
    end
end

local function restoreDashAttributes()
    local character = getDashAttributeCharacter()
    if not character then return end

    if attributeCharacter ~= character then
        captureOriginalDashAttributes(character)
    end

    for _, attributeName in ipairs(dashAttributeNames) do
        character:SetAttribute(attributeName, originalDashAttributes[attributeName])
    end
end

local function setDashAttributeEnabled(enabled)
    dashAttributeEnabled = enabled
    if enabled then
        applyDashAttributes()
    else
        restoreDashAttributes()
    end
    SaveConfig()
end

sections.EspSection1:Toggle({
    Name = "Dash Hack",
    Default = dashAttributeEnabled,
    Callback = function(value)
        setDashAttributeEnabled(value)
        Window:Notify({
            Title = "Dash Attribute",
            Content = value and "Đã áp dụng attribute" or "Đã khôi phục attribute"
        })
    end
}, "DashAttributeToggle")

sections.EspSection1:Slider({
    Name = "Khoảng cách Dash",
    Default = dashAttributeValue,
    Minimum = 1,
    Maximum = 330,
    DisplayMethod = "Value",
    Precision = 0,
    Callback = function(value)
        dashAttributeValue = math.clamp(math.floor(tonumber(value) or dashAttributeValue), 1, 330)
        if dashAttributeEnabled then
            applyDashAttributes()
        end
        SaveConfig()
    end
}, "DashAttributeSlider")

player.CharacterAdded:Connect(function()
    task.wait(1)
    attributeCharacter = nil
    if dashAttributeEnabled then
        applyDashAttributes()
    end
end)

-- Ap dung lai neu config da luu trang thai bat.
if dashAttributeEnabled then
    task.defer(applyDashAttributes)
end

--------------------------------------------------------------------------------------------------------------------------------
local infiniteJumpEnabled = true

-- Basic anti-cheat bypass
local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(...)
    local args = {...}
    local method = getnamecallmethod()
    if method == "FireServer" or method == "InvokeServer" then
        if args[1] == "JumpRequest" or args[1] == "Jump" then
            return
        end
    end
    return old(...)
end)
setreadonly(mt, true)

-- Infinite Jump Logic
UserInputService.JumpRequest:Connect(function()
    if infiniteJumpEnabled then
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            player.Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

sections.EspSection1:Toggle({
    Name = "Nhảy Liên Tục",
    Default = true,
    Callback = function(value)
        infiniteJumpEnabled = value
        Window:Notify({
            Title = "Infinite Jump",
            Content = value and "Enabled" or "Disabled"
        })
    end
}, "InfiniteJumpToggle")

--------------------------------------------------------------------------------------------------------------------------------------------
local noclipEnabled = false

-- Basic anti-cheat bypass
local mt = getrawmetatable(game)
setreadonly(mt, false)
local old = mt.__namecall
mt.__namecall = newcclosure(function(...)
    local args = {...}
    local method = getnamecallmethod()
    if method == "FireServer" or method == "InvokeServer" then
        if args[1] == "Noclip" or args[1] == "Phase" then
            return
        end
    end
    return old(...)
end)
setreadonly(mt, true)

-- Noclip Function
local function noclipRun()
    if noclipEnabled then
        if player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end

-- Connect noclip to RunService
RunService.Stepped:Connect(noclipRun)

-- Noclip Toggle
sections.EspSection1:Toggle({
    Name = "Xuyên Tường",
    Default = false,
    Callback = function(value)
        noclipEnabled = value
        
        if value then
            -- Khi bật Noclip
            if player.Character then
                for _, part in pairs(player.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        else
            -- Khi tắt Noclip
            if player.Character then
                for _, part in pairs(player.Character:GetDescendants()) do
                    if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                        part.CanCollide = true
                    end
                end
            end
        end

        Window:Notify({
            Title = "Noclip",
            Content = value and "Enabled" or "Disabled"
        })
    end
}, "NoclipToggle")

-- Handle character respawn
player.CharacterAdded:Connect(function(character)
    if noclipEnabled then
        wait(0.5) -- Đợi character load
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

-- Handle character respawn
player.CharacterAdded:Connect(function()
    if gravityEnabled then
        wait(0.5) -- Đợi character load
    end
end)

--------------------------------------------------------------------------------------
local antiAFKEnabled = true

-- Toggle UI với tên tiếng Việt
sections.EspSection1:Toggle({
    Name = "Chống AFK",
    Default = true,
    Callback = function(Value)
        antiAFKEnabled = Value
        
        if antiAFKEnabled then
            -- Khi người chơi bị kick vì AFK
            Players.LocalPlayer.Idled:Connect(function()
                if antiAFKEnabled then
                    -- Giả lập click chuột để tránh AFK
                    VirtualUser:Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
                    wait(0.1)
                    VirtualUser:Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
                end
            end)
        end
        
        Window:Notify({
            Title = "Chống AFK",
            Content = Value and "Đã Bật" or "Đã Tắt"
        })
    end
}, "AntiAFKToggle")

-------------------------------------------------------------------------------------------------------------------------------------------------
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local camera = workspace.CurrentCamera
local defaultFOV = 70
local fovEnabled = false
local currentFOV = 100

-- FOV Toggle
sections.Esp2Section1:Toggle({
    Name = "FOV Changer",
    Default = false,
    Callback = function(Value)
        fovEnabled = Value
        if Value then
            -- Lưu FOV mặc định
            defaultFOV = camera.FieldOfView
            camera.FieldOfView = currentFOV
        else
            -- Khôi phục FOV mặc định
            camera.FieldOfView = defaultFOV
        end
        
        Window:Notify({
            Title = "Phạm Vi Quan Sát",
            Content = Value and "Đã Bật" or "Đã Tắt"
        })
    end
}, "FOVToggle")

-- FOV Slider
sections.Esp2Section1:Slider({
    Name = "Điều Chỉnh Tầm",
    Default = 100,
    Minimum = 1,
    Maximum = 200,
    DisplayMethod = "Value",
    Precision = 0,
    Callback = function(Value)
        currentFOV = Value
        if fovEnabled then
            camera.FieldOfView = Value
        end
    end
}, "FOVSlider")

-- Để đảm bảo FOV luôn được cập nhật
RunService.RenderStepped:Connect(function()
    if fovEnabled then
        camera.FieldOfView = currentFOV
    end
end)

------------------------------------------------------------------------------------------------------------------------------------------------------------
local Players = game:GetService("Players")
local UserSettings = UserSettings()
local GameSettings = UserSettings.GameSettings

-- Unlock Camera Distance Toggle
sections.EspSection1:Toggle({
    Name = "Mở Giới Hạn Camera",
    Default = true,
    Callback = function(Value)
        if Value then
            -- Tắt giới hạn camera của Roblox
            if GameSettings.CameraMode == Enum.CameraMode.LockFirstPerson then
                GameSettings.CameraMode = Enum.CameraMode.Classic
            end
            
            -- Set khoảng cách camera tối đa
            Players.LocalPlayer.CameraMaxZoomDistance = math.huge
            GameSettings.CameraZoomSensitivity = 150
            
            -- Đảm bảo luôn được zoom xa
            spawn(function()
                while Value do
                    wait()
                    Players.LocalPlayer.CameraMaxZoomDistance = math.huge
                    Players.LocalPlayer.CameraMinZoomDistance = 0.5
                end
            end)
        else
            -- Reset về mặc định
            Players.LocalPlayer.CameraMaxZoomDistance = 400
            Players.LocalPlayer.CameraMinZoomDistance = 0.5
            GameSettings.CameraZoomSensitivity = 100
        end
        
        Window:Notify({
            Title = "Mở Giới Hạn Camera",
            Content = Value and "Đã Bật" or "Đã Tắt"
        })
    end
}, "UnlockCamDistToggle")


-----------------------------------------------------------------------------------------------------------------------------

local function savePosition(position)
    local data = {
        X = position.X.Scale,
        XOffset = position.X.Offset,
        Y = position.Y.Scale,
        YOffset = position.Y.Offset
    }
    writefile("ui_position.json", HttpService:JSONEncode(data))
end

-- Hàm đọc vị trí đã lưu
local function loadPosition()
    if isfile("ui_position.json") then
        local data = HttpService:JSONDecode(readfile("ui_position.json"))
        return UDim2.new(data.X, data.XOffset, data.Y, data.YOffset)
    end
    return UDim2.new(0.1, 0, 0.7, 0)
end

-- Xóa UI cũ nếu tồn tại
local function clearUI()
    local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
    local oldUI = playerGui:FindFirstChild("MainUI")
    if oldUI then
        oldUI:Destroy()
    end
end

clearUI()

-- Tạo giao diện chính
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MainUI"
ScreenGui.Parent = Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

-- Tạo nút chính
local MainButton = Instance.new("ImageButton")
MainButton.Name = "MainButton"
MainButton.Size = UDim2.new(0, 50, 0, 50)
MainButton.Position = loadPosition() -- Đọc vị trí đã lưu
MainButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainButton.Image = "rbxassetid://88938377157400"
MainButton.BackgroundTransparency = 0
MainButton.Parent = ScreenGui

-- Bo tròn góc
local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0.2, 0)
UICorner.Parent = MainButton

-- Thêm viền
local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(255, 255, 255)
UIStroke.Thickness = 1.5
UIStroke.Transparency = 0.8
UIStroke.Parent = MainButton

local Enabled = false

-- Hiệu ứng nhấn nút
local function buttonEffect()
    local pressInfo = TweenInfo.new(0.1, Enum.EasingStyle.Quad)
    local pressAnim = TweenService:Create(MainButton, pressInfo, {
        Size = UDim2.new(0, 45, 0, 45)
    })
    local releaseAnim = TweenService:Create(MainButton, pressInfo, {
        Size = UDim2.new(0, 50, 0, 50)
    })
    
    pressAnim:Play()
    wait(0.1)
    releaseAnim:Play()
end

-- Kích hoạt RightControl
local function activateRightControl()
    local vim = game:GetService("VirtualInputManager")
    vim:SendKeyEvent(true, Enum.KeyCode.RightControl, false, game)
    wait()
    vim:SendKeyEvent(false, Enum.KeyCode.RightControl, false, game)
end

-- Hiệu ứng chuyển đổi
local function updateToggle()
    if Enabled then
        TweenService:Create(MainButton, TweenInfo.new(0.3), {
            BackgroundColor3 = Color3.fromRGB(0, 170, 255)
        }):Play()
    else
        TweenService:Create(MainButton, TweenInfo.new(0.3), {
            BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        }):Play()
    end
end

MainButton.MouseButton1Click:Connect(function()
    buttonEffect()
    Enabled = not Enabled
    updateToggle()
    activateRightControl()
end)

-- Kéo thả UI với lưu vị trí
local dragging
local dragInput
local dragStart
local startPos

local function update(input)
    local delta = input.Position - dragStart
    local newPosition = UDim2.new(
        startPos.X.Scale,
        startPos.X.Offset + delta.X,
        startPos.Y.Scale,
        startPos.Y.Offset + delta.Y
    )
    MainButton.Position = newPosition
    savePosition(newPosition) -- Lưu vị trí mới
end

MainButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainButton.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

MainButton.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)

----------------------------------------------------------


MacLib:SetFolder("Maclib")
tabs.Settings:InsertConfigSection("Left")

Window.onUnloaded(function()
	print("Unloaded!")
end)

tabs.Esp:Select()
MacLib:LoadAutoLoadConfig()
