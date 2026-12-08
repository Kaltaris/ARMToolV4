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
    Name = "Bật chỉnh Dash Attribute",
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
    Name = "Giá trị Dash Attribute",
    Default = dashAttributeValue,
    Minimum = 1,
    Maximum = 500,
    DisplayMethod = "Value",
    Precision = 0,
    Callback = function(value)
        dashAttributeValue = math.clamp(math.floor(tonumber(value) or dashAttributeValue), 1, 500)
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
