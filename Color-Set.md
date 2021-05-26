## 对象

* **[Color](https://www.npmjs.com/package/color)** 颜色基础对象
* **[ColorRef](https://github.com/design-to-release/cosmic/blob/main/src/base/common/color-ref.ts)** 带模式的颜色基础对象，默认的模式包含 any/light/dark
* **[UIColor](https://github.com/design-to-release/cosmic/blob/main/src/base/browser/style/ui-color.ts)** 颜色模式库，在此添加全局基础配色

## 使用

### CSS方式

运行时即可通过css变量使用，当App切换模式时，变量值会自动切换，达到界面色值变化的效果。

因此，需要在组件中使用css及颜色变量，而非颜色值（或Color对象）。

### JS方式

> 目前不推荐

渲染时，通过ColorRef和模式变量获得当前环境对应的Color并使用。

但目前开发框架没有提供App切换时自动触发所有组件的渲染操作，所以组件内需要注册[AppearanceService](https://github.com/design-to-release/cosmic/blob/main/src/workbench/services/appearance-service.ts)::onModeChanged并完成响应。