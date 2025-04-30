
### 1. Как воспользоваться токенами и компонентами дизайн-системы?

На примере [StylesSaluteTheme](https://github.com/salute-developers/plasma-ios/tree/develop/Themes/StylesSaluteTheme).

1. Подключить в качестве зависимости `StylesSaluteTheme.xcframework` 
2. Подключить в качестве зависимости `SDDSThemeCore.xcframework`
3. Подключить в качестве зависимости `SDDComponents.xcframework`
4. Подключить в качестве зависимости `SDDSIcons.xcframework`

И после этого должны появиться токены:

```
import StylesSaluteTheme

let colorToken = ColorToken.textDefaultAccentAthena
let gradientToken = GradientToken.textDefaultGradientAthena
let shadowToken = ShadowToken.downHardL
let typographyToken = AdaptiveTypographyToken.bodyMBold
let shapeToken = ShapeToken.roundXl
```

Для того, чтобы загрузились шрифты, необходимо вызвать функцию

`Theme.initialize()`