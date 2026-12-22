# Menta MAX custom adapter

## CocoaPods 源说明

`MaxMentaAdapter` 大于 **1.0.34** 的版本只发布在私有 Specs 仓库。安装这些版本时，Podfile 必须引用私有源，否则无法解析：

```ruby
source 'https://github.com/mentasdk/menta-specs.git'
source 'https://cdn.cocoapods.org/'

pod 'MaxMentaAdapter', '1.0.35'
```

如果同时使用大于公共库最后版本的 Menta Global 组件，也需要引用上述私有源：`MentaBaseGlobal` > 1.0.38，`MentaMediationGlobal` > 1.0.35，`MentaVlionGlobal` > 1.0.36，`MentaVlionGlobalAdapter` > 1.0.35。

`MaxMentaAdapter` maps Menta Global formats to MAX:

| MAX format | Menta class |
| --- | --- |
| Banner | `MentaMediationBanner` |
| MREC | `MentaMediationNativeExpress` |
| Banner with `native_express = true` | `MentaMediationNativeExpress` |
| Interstitial | `MentaMediationInterstitial` |
| Rewarded | `MentaMediationRewardVideo` |
| App Open | `MentaMediationSplash` |
| Native | `MentaMediationNativeSelfRender` |

## MAX custom-network configuration

- Adapter class: `MaxMentaAdapter`
- Initialization parameters: `app_id`, `app_key`
- Placement ID: the Menta placement ID for the corresponding format
- Optional custom/server parameter `native_express = true` for a Menta
  NativeExpress placement exposed to MAX as an ad-view format.
- MAX Leader format is rejected because Menta does not expose a matching
  leader-board format.

The adapter forwards load, render/display, click, close and reward callbacks to
MAX. It also calls Menta's winner notification immediately before fullscreen
display and after a native ad is selected for rendering.
