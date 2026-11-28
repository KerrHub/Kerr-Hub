--[[
	WARNING: Heads up! This script has not been verified by ScriptBlox. Use at your own risk!
]]
-- KERR HUB V 1.2 (UI + Search + Settings Base)
-- By biyxznd
-- Discord: https://discord.gg/QxRKp9wNeE

-- RIGHT SHIFT = Open / Close Menu

local function Main()
    local Players = game:GetService("Players")
    local UIS = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")
    local MarketplaceService = game:GetService("MarketplaceService")

    local player = Players.LocalPlayer
    local DISCORD_INVITE = "https://discord.gg/QxRKp9wNeE"
    local DEFAULT_BG_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/oha.jpeg"
    local DEFAULT_LOGO_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/ee9e294b-1188-4e15-a17d-e98e53669cdb.jpeg"
    local DEFAULT_TOGGLE_LOGO_IMAGE = "https://raw.githubusercontent.com/KerrHub/Kerrhub.png/refs/heads/main/ee9e294b-1188-4e15-a17d-e98e53669cdb.jpeg"

    local function notify(msg)
        pcall(function()
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Kerr Hub V 1.2",
                Text = msg,
                Duration = 4
            })
        end)
    end

    notify("Loading Kerr Hub V 1.2 UI...")

    local function getParent()
        local ok, hui = pcall(function()
            return gethui and gethui()
        end)
        if ok and hui then return hui end
        return game:GetService("CoreGui")
    end

    local parent = getParent()
    pcall(function()
        local old = parent:FindFirstChild("KerrHubScripts")
        if old then old:Destroy() end
    end)

    local Defaults = {
        bg = Color3.fromRGB(18,14,20),
        side = Color3.fromRGB(22,17,25),
        row = Color3.fromRGB(29,23,33),
        rowHover = Color3.fromRGB(39,30,44),
        text = Color3.fromRGB(236,237,245),
        sub = Color3.fromRGB(151,136,158),
        ACCENT = Color3.fromRGB(211,164,232),
        off = Color3.fromRGB(58,48,64),
        good = Color3.fromRGB(100,240,180),
        bad = Color3.fromRGB(240,80,100),
        stroke = Color3.fromRGB(49,39,55),
        chip = Color3.fromRGB(25,19,28)
    }

    local C = {}
    for k,v in pairs(Defaults) do C[k] = v end

    local function make(class, props, par)
        local obj = Instance.new(class)
        for k,v in pairs(props or {}) do
            obj[k] = v
        end
        if par then obj.Parent = par end
        return obj
    end

    local function corner(obj, radius)
        make("UICorner", {CornerRadius=UDim.new(0,radius)}, obj)
    end

    local function outline(obj)
        make("UIStroke", {Color=C.stroke, Thickness=1}, obj)
    end

    local function tween(obj, duration, props)
        TweenService:Create(
            obj,
            TweenInfo.new(duration, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
            props
        ):Play()
    end

    local gui = make("ScreenGui", {
        Name="KerrHubScripts",
        ResetOnSpawn=false,
        DisplayOrder=999,
        ZIndexBehavior=Enum.ZIndexBehavior.Sibling
    }, parent)

    local WIN_W, WIN_H = 820, 560
    local window = make("Frame", {
        Name="Window",
        Size=UDim2.fromOffset(WIN_W,WIN_H),
        Position=UDim2.new(0.5,-90,0.5,0),
        AnchorPoint=Vector2.new(0.5,0.5),
        BackgroundColor3=C.bg,
        BorderSizePixel=0,
        ClipsDescendants=true
    },gui)
    corner(window,12)
    outline(window)

    -- CUSTOM BACKGROUND IMAGE LAYER
    local bgImage = make("ImageLabel", {
        Name="CustomBackground",
        Size=UDim2.fromScale(1,1),
        Position=UDim2.fromScale(0,0),
        BackgroundTransparency=1,
        Image="",
        ImageTransparency=0.35,
        ScaleType=Enum.ScaleType.Crop,
        ZIndex=0,
        Visible=false
    }, window)
    corner(bgImage, 12)

    local scale = make("UIScale",{Scale=1},window)
    local baseScale = 1
    pcall(function()
        local size = workspace.CurrentCamera.ViewportSize
        baseScale = math.clamp(math.min((size.X-280)/WIN_W,(size.Y-40)/WIN_H),0.5,1)
    end)
    scale.Scale = baseScale

    local header = make("Frame",{
        Size=UDim2.new(1,0,0,64),
        BackgroundTransparency=1,
        ZIndex=2
    },window)
    make("Frame",{Size=UDim2.new(0,1,1,0),Position=UDim2.fromOffset(100,0),BackgroundColor3=C.stroke,BorderSizePixel=0,ZIndex=2},window)

    local searchFrame=make("Frame",{
        Name="SearchContainer",
        Size=UDim2.fromOffset(170,30),
        Position=UDim2.new(1,-258,0,17),
        BackgroundColor3=C.chip,
        BorderSizePixel=0
    },header)
    corner(searchFrame,8)
    outline(searchFrame)

    local searchLens=make("Frame",{
        Size=UDim2.fromOffset(9,9),
        Position=UDim2.fromOffset(10,8),
        BackgroundTransparency=1,
        BorderSizePixel=0
    },searchFrame)
    corner(searchLens,8)
    make("UIStroke",{Color=C.sub,Thickness=1.7},searchLens)
    make("Frame",{
        Size=UDim2.fromOffset(6,2),
        Position=UDim2.fromOffset(17,18),
        Rotation=45,
        BackgroundColor3=C.sub,
        BorderSizePixel=0
    },searchFrame)

    local searchBox=make("TextBox",{
        Name="Search",
        Size=UDim2.new(1,-34,1,0),
        Position=UDim2.fromOffset(29,0),
        BackgroundTransparency=1,
        Text="",
        PlaceholderText="Search settings",
        PlaceholderColor3=C.sub,
        TextColor3=C.text,
        Font=Enum.Font.Gotham,
        TextSize=10,
        TextXAlignment=Enum.TextXAlignment.Left,
        ClearTextOnFocus=false,
        BorderSizePixel=0
    },searchFrame)

    -- BIG LOGO (44x44)
    local logo = make("Frame",{
        Name="Logo",
        Size=UDim2.fromOffset(44,44),
        Position=UDim2.fromOffset(28,10),
        BackgroundColor3=C.ACCENT,
        BorderSizePixel=0,
        ClipsDescendants=true
    },header)
    corner(logo,12)
    local logoGradient = make("UIGradient",{
        Color=ColorSequence.new(C.ACCENT,Color3.fromRGB(157,116,190)),
        Rotation=45
    },logo)

    local logoLetterShadow = make("TextLabel",{
        Name="LogoLetterShadow",
        Size=UDim2.fromScale(1,1),
        Position=UDim2.fromOffset(1,2),
        BackgroundTransparency=1,
        Text="K",
        Font=Enum.Font.GothamBlack,
        TextSize=28,
        TextColor3=Color3.fromRGB(89,52,112),
        TextXAlignment=Enum.TextXAlignment.Center,
        TextYAlignment=Enum.TextYAlignment.Center,
        Rotation=-8
    },logo)

    local logoLetter = make("TextLabel",{
        Name="LogoLetter",
        Size=UDim2.fromScale(1,1),
        BackgroundTransparency=1,
        Text="K",
        Font=Enum.Font.GothamBlack,
        TextSize=28,
        TextColor3=Color3.fromRGB(255,250,255),
        TextStrokeColor3=Color3.fromRGB(142,92,170),
        TextStrokeTransparency=0.55,
        TextXAlignment=Enum.TextXAlignment.Center,
        TextYAlignment=Enum.TextYAlignment.Center,
        Rotation=-8
    },logo)

    local logoImage = make("ImageLabel",{
        Name="CustomLogo",
        Size=UDim2.fromScale(1,1),
        Position=UDim2.fromScale(0,0),
        BackgroundTransparency=1,
        Image="",
        ScaleType=Enum.ScaleType.Crop,
        ZIndex=3,
        Visible=false
    },logo)
    corner(logoImage,12)

    make("TextLabel",{
        Size=UDim2.fromOffset(240,18),
        Position=UDim2.fromOffset(120,15),
        BackgroundTransparency=1,
        Text="Kerr Hub",
        Font=Enum.Font.GothamBold,
        TextSize=16,
        TextColor3=C.text,
        TextXAlignment=Enum.TextXAlignment.Left
    },header)

    local gameTitleLabel=make("TextLabel",{
        Name="ExperienceName",
        Size=UDim2.fromOffset(260,14),
        Position=UDim2.fromOffset(120,35),
        BackgroundTransparency=1,
        Text="V 1.2 · by biyxznd · "..DISCORD_INVITE,
        Font=Enum.Font.Gotham,
        TextSize=10,
        TextColor3=C.sub,
        TextXAlignment=Enum.TextXAlignment.Left,
        TextTruncate=Enum.TextTruncate.AtEnd
    },header)

    local function headerButton(txt,x)
        local b=make("TextButton",{
            Size=UDim2.fromOffset(30,26),
            Position=UDim2.new(1,x,0,19),
            BackgroundColor3=C.row,
            Text=txt,
            TextColor3=C.text,
            Font=Enum.Font.GothamBold,
            TextSize=12,
            BorderSizePixel=0,
            AutoButtonColor=false
        },header)
        corner(b,7)
        outline(b)
        return b
    end

    local closeBtn=headerButton("X",-46)
    local minBtn=headerButton("-",-82)

    local dragging,dragStart,startPos
    header.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            dragging=true
            dragStart=input.Position
            startPos=window.Position
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
            local delta=input.Position-dragStart
            window.Position=UDim2.new(startPos.X.Scale,startPos.X.Offset+delta.X,startPos.Y.Scale,startPos.Y.Offset+delta.Y)
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            dragging=false
        end
    end)

    local sidebar=make("Frame",{
        Size=UDim2.new(0,100,1,0),
        Position=UDim2.fromOffset(0,0),
        BackgroundTransparency=1,
        ZIndex=2
    },window)

    local tabList=make("Frame",{
        Size=UDim2.new(1,-12,1,-132),
        Position=UDim2.fromOffset(6,78),
        BackgroundTransparency=1
    },sidebar)

    make("UIListLayout",{
        Padding=UDim.new(0,6),
        SortOrder=Enum.SortOrder.LayoutOrder
    },tabList)

    local profile=make("Frame",{
        Name="PlayerProfile",
        Size=UDim2.new(1,-12,0,106),
        Position=UDim2.new(0,6,1,-112),
        BackgroundColor3=C.row,
        BorderSizePixel=0
    },sidebar)
    corner(profile,10)
    outline(profile)

    local avatar=make("ImageLabel",{
        Name="Avatar",
        Size=UDim2.fromOffset(34,34),
        Position=UDim2.new(0.5,-17,0,6),
        BackgroundColor3=C.chip,
        Image="",
        ScaleType=Enum.ScaleType.Crop,
        BorderSizePixel=0
    },profile)
    corner(avatar,17)
    outline(avatar)

    make("TextLabel",{
        Name="PlayerDisplayName",
        Size=UDim2.new(1,-8,0,15),
        Position=UDim2.fromOffset(4,43),
        BackgroundTransparency=1,
        Text=player.DisplayName,
        Font=Enum.Font.GothamBold,
        TextSize=9,
        TextColor3=C.text,
        TextXAlignment=Enum.TextXAlignment.Center,
        TextTruncate=Enum.TextTruncate.AtEnd
    },profile)

    make("TextLabel",{
        Name="PlayerUsername",
        Size=UDim2.new(1,-8,0,13),
        Position=UDim2.fromOffset(4,58),
        BackgroundTransparency=1,
        Text="@"..player.Name,
        Font=Enum.Font.Gotham,
        TextSize=8,
        TextColor3=C.sub,
        TextXAlignment=Enum.TextXAlignment.Center,
        TextTruncate=Enum.TextTruncate.AtEnd
    },profile)

    local profileGameLabel=make("TextLabel",{
        Name="CurrentExperience",
        Size=UDim2.new(1,-8,0,15),
        Position=UDim2.fromOffset(4,77),
        BackgroundTransparency=1,
        Text=game.Name,
        Font=Enum.Font.Gotham,
        TextSize=7,
        TextColor3=C.sub,
        TextXAlignment=Enum.TextXAlignment.Center,
        TextTruncate=Enum.TextTruncate.AtEnd
    },profile)

    task.spawn(function()
        local ok,thumbnail=pcall(function()
            return Players:GetUserThumbnailAsync(
                player.UserId,
                Enum.ThumbnailType.HeadShot,
                Enum.ThumbnailSize.Size100x100
            )
        end)
        if ok and avatar and avatar.Parent then
            avatar.Image=thumbnail
        end
    end)

    task.spawn(function()
        local ok,info=pcall(function()
            return MarketplaceService:GetProductInfo(game.PlaceId)
        end)
        if ok and info and info.Name then
            if profileGameLabel and profileGameLabel.Parent then
                profileGameLabel.Text=info.Name
            end
            if gameTitleLabel and gameTitleLabel.Parent then
                gameTitleLabel.Text="V 1.2 · by biyxznd · "..info.Name
            end
        end
    end)

    local content=make("Frame",{
        Size=UDim2.new(1,-126,1,-112),
        Position=UDim2.fromOffset(114,70),
        BackgroundTransparency=1,
        ZIndex=2
    },window)

    local status=make("TextLabel",{
        Size=UDim2.new(1,-126,0,24),
        Position=UDim2.new(0,114,1,-36),
        BackgroundTransparency=1,
        Text="READY",
        Font=Enum.Font.GothamBold,
        TextSize=11,
        TextColor3=C.good,
        TextXAlignment=Enum.TextXAlignment.Left,
        ZIndex=2
    },window)

    local function setStatus(txt,col)
        status.Text="● "..txt
        status.TextColor3=col or C.good
    end

    local pages,tabs={},{}
    local tabIcons={Settings="S"}
    local activePage="Settings"
    local searchableRows={}

    local function applySearchFilter()
        local q=searchBox.Text:lower():match("^%s*(.-)%s*$")
        if q=="" then
            for _,entry in ipairs(searchableRows) do
                entry.row.Visible=true
            end
            for n,p in pairs(pages) do
                p.Visible=(n==activePage)
            end
            return
        end

        local pageMatches={}
        for _,entry in ipairs(searchableRows) do
            local matched=entry.text:find(q,1,true)~=nil
            entry.row.Visible=matched
            if matched and entry.pageName then
                pageMatches[entry.pageName]=true
            end
        end

        for n,p in pairs(pages) do
            p.Visible=(pageMatches[n]==true)
        end
    end

    local function registerSearchable(row,pageName,extraTexts)
        local parts={}
        for _,desc in ipairs(row:GetDescendants()) do
            if desc:IsA("TextLabel") or desc:IsA("TextButton") then
                if desc.Text and desc.Text~="" then
                    table.insert(parts,desc.Text)
                end
            end
        end
        for _,t in ipairs(extraTexts or {}) do
            if t and t~="" then
                table.insert(parts,t)
            end
        end
        table.insert(searchableRows,{
            row=row,
            pageName=pageName,
            text=table.concat(parts," "):lower()
        })
    end

    local function showPage(name)
        activePage=name
        local q=searchBox.Text:lower():match("^%s*(.-)%s*$")
        if q~="" then
            searchBox.Text=""
            return
        end

        for n,p in pairs(pages) do p.Visible=(n==name) end
        for n,t in pairs(tabs) do
            local active=n==name
            t.btn.BackgroundColor3=active and C.row or C.side
            t.btn.TextColor3=active and C.text or C.sub
            t.bar.Visible=active
        end
    end

    local function newTab(name,order)
        local b=make("TextButton",{
            Size=UDim2.new(1,-8,0,54),
            BackgroundColor3=C.side,
            Text=(tabIcons[name] or "•").."\n"..name,
            Font=Enum.Font.GothamBold,
            TextSize=11,
            TextColor3=C.sub,
            TextXAlignment=Enum.TextXAlignment.Center,
            AutoButtonColor=false,
            LayoutOrder=order,
            BorderSizePixel=0
        },tabList)
        corner(b,9)

        local bar=make("Frame",{
            Size=UDim2.fromOffset(3,20),
            Position=UDim2.new(0,2,0.5,-10),
            BackgroundColor3=C.ACCENT,
            BorderSizePixel=0,
            Visible=false
        },b)
        corner(bar,2)

        tabs[name]={btn=b,bar=bar}
        pages[name]=make("Frame",{
            Size=UDim2.fromScale(1,1),
            BackgroundTransparency=1,
            Visible=false
        },content)
        pages[name]:SetAttribute("TabName",name)

        b.MouseButton1Click:Connect(function()
            showPage(name)
        end)
        return pages[name]
    end

    local function getPageName(container)
        local cur=container
        while cur and cur~=gui do
            local tabName=cur:GetAttribute("TabName")
            if tabName then return tabName end
            cur=cur.Parent
        end
        return nil
    end

    local function column(page,x,w,title)
        make("TextLabel",{
            Size=UDim2.new(w,-8,0,18),
            Position=UDim2.new(x,0,0,0),
            BackgroundTransparency=1,
            Text=title,
            Font=Enum.Font.GothamBold,
            TextSize=12,
            TextColor3=C.text,
            TextXAlignment=Enum.TextXAlignment.Left
        },page)

        local col=make("ScrollingFrame",{
            Size=UDim2.new(w,-8,1,-26),
            Position=UDim2.new(x,0,0,26),
            BackgroundColor3=C.side,
            BackgroundTransparency=0,
            BorderSizePixel=0,
            ScrollBarThickness=3,
            ScrollBarImageColor3=C.off,
            AutomaticCanvasSize=Enum.AutomaticSize.Y,
            CanvasSize=UDim2.new()
        },page)

        corner(col,10)
        outline(col)
        make("UIPadding",{
            PaddingTop=UDim.new(0,8),
            PaddingLeft=UDim.new(0,8),
            PaddingRight=UDim.new(0,8),
            PaddingBottom=UDim.new(0,8)
        },col)
        corner(col,9)
        outline(col)
        make("UIListLayout",{
            Padding=UDim.new(0,8),
            SortOrder=Enum.SortOrder.LayoutOrder
        },col)

        return col
    end

    local function sliderRow(col,order,title,min,max,default,suffix,callback)
        local row=make("Frame",{
            Size=UDim2.new(1,0,0,52),
            BackgroundColor3=C.row,
            BorderSizePixel=0,
            LayoutOrder=order
        },col)
        corner(row,9)

        make("TextLabel",{
            Size=UDim2.new(0.6,0,0,16),
            Position=UDim2.fromOffset(14,8),
            BackgroundTransparency=1,
            Text=title,
            Font=Enum.Font.GothamBold,
            TextSize=12,
            TextColor3=C.text,
            TextXAlignment=Enum.TextXAlignment.Left
        },row)

        local valueLabel=make("TextLabel",{
            Size=UDim2.new(0.4,-14,0,16),
            Position=UDim2.new(0.6,0,0,8),
            BackgroundTransparency=1,
            Text="",
            Font=Enum.Font.GothamBold,
            TextSize=12,
            TextColor3=C.text,
            TextXAlignment=Enum.TextXAlignment.Right
        },row)

        local track=make("Frame",{
            Size=UDim2.new(1,-28,0,4),
            Position=UDim2.fromOffset(14,38),
            BackgroundColor3=C.off,
            BorderSizePixel=0
        },row)
        corner(track,2)

        local fill=make("Frame",{
            Size=UDim2.fromScale(0,1),
            BackgroundColor3=C.ACCENT,
            BorderSizePixel=0
        },track)
        corner(fill,2)

        local hit=make("TextButton",{
            Size=UDim2.new(1,-28,0,24),
            Position=UDim2.fromOffset(14,28),
            BackgroundTransparency=1,
            Text=""
        },row)

        local function setValue(v,silent)
            v=math.clamp(math.floor(v+0.5),min,max)
            local a=(v-min)/(max-min)
            fill.Size=UDim2.fromScale(a,1)
            valueLabel.Text=tostring(v)..suffix
            if not silent then callback(v) end
        end

        local function fromX(x)
            setValue(min+(max-min)*math.clamp(
                (x-track.AbsolutePosition.X)/track.AbsoluteSize.X,0,1
            ))
        end

        local draggingSlider=false
        hit.InputBegan:Connect(function(input)
            if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
                draggingSlider=true
                fromX(input.Position.X)
            end
        end)

        UIS.InputChanged:Connect(function(input)
            if draggingSlider and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
                fromX(input.Position.X)
            end
        end)

        UIS.InputEnded:Connect(function(input)
            if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
                draggingSlider=false
            end
        end)

        setValue(default,true)
        registerSearchable(row,getPageName(col),{title})
    end

    local function buttonRow(col,order,text,color,callback)
        local b=make("TextButton",{
            Size=UDim2.new(1,0,0,38),
            BackgroundColor3=color or C.row,
            Text=text,
            Font=Enum.Font.GothamBold,
            TextSize=12,
            TextColor3=C.text,
            AutoButtonColor=false,
            BorderSizePixel=0,
            LayoutOrder=order
        },col)
        corner(b,9)
        b.MouseButton1Click:Connect(callback)
        registerSearchable(b,getPageName(col),{text})
        return b
    end

    -- SETTINGS
    local settingsTab=newTab("Settings",1)
    local settingsLeft=column(settingsTab,0,0.5,"CUSTOMIZE COLOURS")
    local settingsRight=column(settingsTab,0.5,0.5,"APPEARANCE")

    local function toHex(color)
        return string.format("#%02X%02X%02X",
            math.floor(color.R*255+0.5),
            math.floor(color.G*255+0.5),
            math.floor(color.B*255+0.5))
    end

    local function parseHex(value)
        value=value:gsub("#","")
        if #value~=6 or not value:match("^%x%x%x%x%x%x$") then return nil end
        local r=tonumber(value:sub(1,2),16)
        local g=tonumber(value:sub(3,4),16)
        local b=tonumber(value:sub(5,6),16)
        return Color3.fromRGB(r,g,b)
    end

    local function applyThemeColor(key,newColor)
        local oldColor=C[key]
        C[key]=newColor

        for _,obj in ipairs(gui:GetDescendants()) do
            pcall(function()
                if obj:IsA("GuiObject") and obj.BackgroundColor3==oldColor then
                    obj.BackgroundColor3=newColor
                end
                if (obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox")) and obj.TextColor3==oldColor then
                    obj.TextColor3=newColor
                end
                if obj:IsA("UIStroke") and obj.Color==oldColor then
                    obj.Color=newColor
                end
                if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
                    if obj.ImageColor3==oldColor then obj.ImageColor3=newColor end
                end
            end)
        end

        logo.BackgroundColor3=C.ACCENT
        logoGradient.Color=ColorSequence.new(C.ACCENT,Color3.fromRGB(157,116,190))
        setStatus("UPDATED "..key:upper().." COLOUR")
    end

    local colorNames={
        "bg","side","row","rowHover","text","sub",
        "ACCENT","off","good","bad","stroke","chip"
    }

    for i,key in ipairs(colorNames) do
        local row=make("Frame",{
            Size=UDim2.new(1,0,0,44),
            BackgroundColor3=C.row,
            BorderSizePixel=0,
            LayoutOrder=i
        },settingsLeft)
        corner(row,8)

        make("TextLabel",{
            Size=UDim2.new(0.42,0,1,0),
            Position=UDim2.fromOffset(10,0),
            BackgroundTransparency=1,
            Text=key,
            Font=Enum.Font.GothamBold,
            TextSize=11,
            TextColor3=C.text,
            TextXAlignment=Enum.TextXAlignment.Left
        },row)

        local input=make("TextBox",{
            Size=UDim2.new(0.52,0,0,28),
            Position=UDim2.new(0.45,0,0.5,-14),
            BackgroundColor3=C.chip,
            Text=toHex(C[key]),
            Font=Enum.Font.GothamBold,
            TextSize=11,
            TextColor3=C.text,
            ClearTextOnFocus=false,
            BorderSizePixel=0
        },row)
        corner(input,6)

        input.FocusLost:Connect(function()
            local color=parseHex(input.Text)
            if color then
                applyThemeColor(key,color)
                input.Text=toHex(color)
            else
                input.Text=toHex(C[key])
                setStatus("INVALID HEX COLOUR",C.bad)
            end
        end)
        registerSearchable(row,getPageName(settingsLeft),{key,"color","colour","theme"})
    end

    buttonRow(settingsLeft,20,"RESET ALL COLOURS",C.ACCENT,function()
        for key,color in pairs(Defaults) do
            applyThemeColor(key,color)
        end
        for _,obj in ipairs(settingsLeft:GetDescendants()) do
            if obj:IsA("TextBox") then
                local key=obj.Parent:FindFirstChildWhichIsA("TextLabel")
                if key and C[key.Text] then obj.Text=toHex(C[key.Text]) end
            end
        end
        setStatus("DEFAULT COLOURS RESTORED")
    end)

    buttonRow(settingsLeft,21,"PINK THEME",C.row,function()
        local theme={
            ACCENT=Color3.fromRGB(255,85,160),
            bg=Color3.fromRGB(24,12,25),
            side=Color3.fromRGB(24,12,25),
            row=Color3.fromRGB(48,25,48),
            rowHover=Color3.fromRGB(65,32,62)
        }
        for k,v in pairs(theme) do applyThemeColor(k,v) end
    end)

    buttonRow(settingsLeft,22,"BLUE THEME",C.row,function()
        local theme={
            ACCENT=Color3.fromRGB(65,155,255),
            bg=Color3.fromRGB(10,18,30),
            side=Color3.fromRGB(10,18,30),
            row=Color3.fromRGB(20,35,55),
            rowHover=Color3.fromRGB(30,50,75)
        }
        for k,v in pairs(theme) do applyThemeColor(k,v) end
    end)

    buttonRow(settingsLeft,23,"PURPLE THEME",C.row,function()
        local theme={
            ACCENT=Color3.fromRGB(165,100,255),
            bg=Color3.fromRGB(18,13,29),
            side=Color3.fromRGB(18,13,29),
            row=Color3.fromRGB(34,25,52),
            rowHover=Color3.fromRGB(48,34,72)
        }
        for k,v in pairs(theme) do applyThemeColor(k,v) end
    end)

    -- CUSTOM BACKGROUND IMAGE LOADER (GITHUB URL / ROBLOX ASSET ID)
    local function applyBackgroundImage(source)
        source = tostring(source or ""):match("^%s*(.-)%s*$")
        if source == "" then
            bgImage.Image = ""
            bgImage.Visible = false
            setStatus("BACKGROUND IMAGE CLEARED")
            return
        end

        source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
        if source:find("github.com") and source:find("/blob/") then
            source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
        end

        if source:match("^%d+$") then
            bgImage.Image = "rbxassetid://" .. source
            bgImage.Visible = true
            setStatus("BACKGROUND IMAGE APPLIED")
            return
        elseif source:match("^rbxassetid://") then
            bgImage.Image = source
            bgImage.Visible = true
            setStatus("BACKGROUND IMAGE APPLIED")
            return
        end

        if source:match("^https?://") then
            setStatus("LOADING GITHUB IMAGE...", C.ACCENT)
            task.spawn(function()
                local ok, err = pcall(function()
                    if not (writefile and getcustomasset) then
                        error("Executor missing writefile/getcustomasset")
                    end
                    local data = game:HttpGet(source)
                    if not data or #data == 0 then
                        error("Empty image response")
                    end
                    local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
                    ext = ext:lower()
                    if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
                        ext = "jpg"
                    end
                    local fileName = "KerrHub_CustomBG." .. ext
                    writefile(fileName, data)
                    local assetId = getcustomasset(fileName)
                    bgImage.Image = assetId
                    bgImage.Visible = true
                end)
                if ok then
                    setStatus("GITHUB BACKGROUND APPLIED")
                else
                    setStatus("FAILED TO LOAD IMAGE: " .. tostring(err), C.bad)
                end
            end)
            return
        end

        setStatus("INVALID GITHUB URL OR ASSET ID", C.bad)
    end

    -- CUSTOM LOGO LOADER (GITHUB URL / ROBLOX ASSET ID)
    local function applyLogoImage(source)
        source = tostring(source or ""):match("^%s*(.-)%s*$")
        if source == "" then
            logoImage.Image = ""
            logoImage.Visible = false
            logoLetter.Visible = true
            logoLetterShadow.Visible = true
            return
        end

        source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
        if source:find("github.com") and source:find("/blob/") then
            source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
        end

        if source:match("^%d+$") then
            logoImage.Image = "rbxassetid://" .. source
            logoImage.Visible = true
            logoLetter.Visible = false
            logoLetterShadow.Visible = false
            return
        elseif source:match("^rbxassetid://") then
            logoImage.Image = source
            logoImage.Visible = true
            logoLetter.Visible = false
            logoLetterShadow.Visible = false
            return
        end

        if source:match("^https?://") then
            task.spawn(function()
                local ok = pcall(function()
                    if not (writefile and getcustomasset) then
                        error("Executor missing writefile/getcustomasset")
                    end
                    local data = game:HttpGet(source)
                    if not data or #data == 0 then
                        error("Empty logo response")
                    end
                    local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
                    ext = ext:lower()
                    if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
                        ext = "jpg"
                    end
                    local fileName = "KerrHub_CustomLogo." .. ext
                    writefile(fileName, data)
                    local assetId = getcustomasset(fileName)
                    logoImage.Image = assetId
                    logoImage.Visible = true
                    logoLetter.Visible = false
                    logoLetterShadow.Visible = false
                end)
                if not ok then
                    logoImage.Visible = false
                    logoLetter.Visible = true
                    logoLetterShadow.Visible = true
                end
            end)
        end
    end

    -- CUSTOM TOGGLE BUTTON LOGO LOADER (GITHUB URL / ROBLOX ASSET ID)
    local toggleLogoImage
    local function applyToggleLogoImage(source)
        if not toggleLogoImage then return end
        source = tostring(source or ""):match("^%s*(.-)%s*$")
        if source == "" then
            toggleLogoImage.Image = ""
            toggleLogoImage.Visible = false
            return
        end

        source = source:gsub("^Https://", "https://"):gsub("^Http://", "http://")
        if source:find("github.com") and source:find("/blob/") then
            source = source:gsub("github.com", "raw.githubusercontent.com"):gsub("/blob/", "/")
        end

        if source:match("^%d+$") then
            toggleLogoImage.Image = "rbxassetid://" .. source
            toggleLogoImage.Visible = true
            return
        elseif source:match("^rbxassetid://") then
            toggleLogoImage.Image = source
            toggleLogoImage.Visible = true
            return
        end

        if source:match("^https?://") then
            task.spawn(function()
                local ok = pcall(function()
                    if not (writefile and getcustomasset) then
                        error("Executor missing writefile/getcustomasset")
                    end
                    local data = game:HttpGet(source)
                    if not data or #data == 0 then
                        error("Empty toggle logo response")
                    end
                    local ext = source:match("%.([a-zA-Z0-9]+)%??") or "jpg"
                    ext = ext:lower()
                    if ext ~= "png" and ext ~= "jpg" and ext ~= "jpeg" and ext ~= "webp" then
                        ext = "jpg"
                    end
                    local fileName = "KerrHub_CustomToggleLogo." .. ext
                    writefile(fileName, data)
                    local assetId = getcustomasset(fileName)
                    toggleLogoImage.Image = assetId
                    toggleLogoImage.Visible = true
                end)
                if not ok then
                    toggleLogoImage.Visible = false
                end
            end)
        end
    end

    sliderRow(settingsRight, 2, "Background Image Opacity", 10, 100, 65, "%", function(v)
        bgImage.ImageTransparency = 1 - (v / 100)
    end)

    local transparency=0
    sliderRow(settingsRight,4,"Window Transparency",0,50,0,"%",function(v)
        transparency=v/100
        window.BackgroundTransparency=transparency
    end)

    sliderRow(settingsRight,5,"UI Scale",50,125,100,"%",function(v)
        baseScale=v/100
        scale.Scale=baseScale
    end)

    buttonRow(settingsRight,6,"RESET APPEARANCE",C.row,function()
        window.BackgroundTransparency=0
        transparency=0
        baseScale=1
        scale.Scale=baseScale
        applyBackgroundImage(DEFAULT_BG_IMAGE)
        applyLogoImage(DEFAULT_LOGO_IMAGE)
        applyToggleLogoImage(DEFAULT_TOGGLE_LOGO_IMAGE)
        bgImage.ImageTransparency=0.35
        setStatus("APPEARANCE RESET")
    end)

    buttonRow(settingsRight,7,"COPY DISCORD INVITE",C.row,function()
        if setclipboard then
            pcall(setclipboard,DISCORD_INVITE)
            setStatus("DISCORD INVITE COPIED")
        else
            print("Kerr Hub Discord: "..DISCORD_INVITE)
            setStatus("DISCORD PRINTED TO CONSOLE",C.sub)
        end
    end)

    buttonRow(settingsRight,8,"UNLOAD SCRIPT",C.ACCENT,function()
        gui:Destroy()
    end)

    -- MENU CONTROLS
    local isOpen=true
    local minimized=false
    local animToken=0
    local toggleBtn
    local toggleStroke

    local function setOpen(v)
        isOpen = v and true or false
        animToken = animToken + 1
        local token = animToken

        if toggleBtn and toggleBtn.Parent then
            toggleBtn.TextColor3 = isOpen and C.ACCENT or C.sub
        end
        if toggleStroke and toggleStroke.Parent then
            toggleStroke.Color = isOpen and C.ACCENT or C.stroke
        end

        if isOpen then
            window.Visible = true
            scale.Scale = baseScale * 0.92
            TweenService:Create(
                scale,
                TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
                {Scale = baseScale}
            ):Play()
        else
            tween(scale, 0.15, {Scale = baseScale * 0.92})
            task.delay(0.15, function()
                if animToken == token and not isOpen then
                    window.Visible = false
                end
            end)
        end
    end

    local function setMinimized(v)
        minimized=v
        content.Visible=not v
        sidebar.Visible=not v
        status.Visible=not v
        tween(window,0.2,{
            Size=v and UDim2.fromOffset(WIN_W,64) or UDim2.fromOffset(WIN_W,WIN_H)
        })
    end

    -- BIG FLOATING TOGGLE BUTTON (64x64 + CUSTOM LOGO + DRAGGABLE + CLICK TO OPEN/CLOSE)
    toggleBtn = make("TextButton", {
        Name="KerrHubToggle",
        Size=UDim2.fromOffset(64,64),
        Position=UDim2.new(0,18,0.5,-32),
        BackgroundColor3=C.row,
        Text="KH",
        Font=Enum.Font.GothamBlack,
        TextSize=18,
        TextColor3=C.ACCENT,
        BorderSizePixel=0,
        AutoButtonColor=false,
        ClipsDescendants=true,
        ZIndex=50
    }, gui)
    corner(toggleBtn, 16)
    toggleStroke = make("UIStroke", {Color=C.ACCENT, Thickness=1.5}, toggleBtn)

    toggleLogoImage = make("ImageLabel", {
        Name="CustomToggleLogo",
        Size=UDim2.fromScale(1,1),
        Position=UDim2.fromScale(0,0),
        BackgroundTransparency=1,
        Image="",
        ScaleType=Enum.ScaleType.Crop,
        ZIndex=51,
        Visible=false
    }, toggleBtn)
    corner(toggleLogoImage, 16)

    local toggleDragging = false
    local toggleMoved = false
    local toggleDragStart, toggleStartPos

    toggleBtn.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            toggleDragging = true
            toggleMoved = false
            toggleDragStart = input.Position
            toggleStartPos = toggleBtn.Position
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if toggleDragging and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then
            local delta = input.Position - toggleDragStart
            if delta.Magnitude > 8 then
                toggleMoved = true
            end
            toggleBtn.Position = UDim2.new(
                toggleStartPos.X.Scale,
                toggleStartPos.X.Offset + delta.X,
                toggleStartPos.Y.Scale,
                toggleStartPos.Y.Offset + delta.Y
            )
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            toggleDragging = false
        end
    end)

    toggleBtn.MouseButton1Click:Connect(function()
        if not toggleMoved then
            setOpen(not isOpen)
        end
        toggleMoved = false
    end)

    minBtn.MouseButton1Click:Connect(function()
        setMinimized(not minimized)
    end)

    closeBtn.MouseButton1Click:Connect(function()
        setOpen(false)
    end)

    searchBox:GetPropertyChangedSignal("Text"):Connect(applySearchFilter)

    UIS.InputBegan:Connect(function(input,processed)
        if input.KeyCode==Enum.KeyCode.RightShift then
            setOpen(not isOpen)
            return
        end
    end)

    applyBackgroundImage(DEFAULT_BG_IMAGE)
    applyLogoImage(DEFAULT_LOGO_IMAGE)
    applyToggleLogoImage(DEFAULT_TOGGLE_LOGO_IMAGE)
    showPage("Settings")
    setStatus("READY | RIGHT SHIFT / KH TOGGLE")
    notify("Kerr Hub V 1.2 UI Loaded!")
end

local ok,err=pcall(Main)
if not ok then
    warn("[Kerr Hub V 1.2] Failed to load: "..tostring(err))
end
