## Global Theme Management

<span align="center">

![image](https://raw.githubusercontent.com/russkyc/modern-controls-wpf/master/Russkyc.ModernControls.WPF.Demo/Resources/ThemeManagementDemo.gif)

</span>

### Using the Theme Manager

Imports
```csharp
using org.russkyc.moderncontrols.Helpers;
```

Adding Base or Color Themes

```csharp
ThemeManager.Instance.AddBaseTheme("Light","pack://application:,,,/Russkyc.ModernControls.WPF;component/Themes/BaseTheme/DefaultLight.xaml");
ThemeManager.Instance.AddColorTheme("Blue","pack://application:,,,/Russkyc.ModernControls.WPF;component/Themes/ColorThemes/Blue.xaml");
```

Changing Base or Color Themes (Live)

```csharp
ThemeManager.Instance.SetBaseTheme("Dark");
ThemeManager.Instance.SetColorTheme("Blue");
```

Get List of Base or Color Themes (names)
```csharp
ThemeManager.Instance.GetBaseThemes();
ThemeManager.Instance.GetColorThemes();
```

Removing Base or Color Themes

```csharp
ThemeManager.Instance.RemoveBaseTheme("Light");
ThemeManager.Instance.RemoveColorTheme("Blue");
```

## Default Color Themes

#### Base Themes:
- Light
- Dark

#### Color Themes:
- Blue
- Gray
- Green
- Lime
- Orange
- Pink
- Purple
- Red
- Teal
- Yellow

---