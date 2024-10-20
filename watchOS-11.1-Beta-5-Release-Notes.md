October 14, 2024 at 2:33 PM

**StoreKit**
Resolved Issues

Fixed: In StoreKit Testing in Xcode, the offer identifier in the subscription renewal info might be reported incorrectly for offer codes. (133774710)

**SwiftUI**
Resolved Issues

Fixed: Using if #available in @WidgetBundleBuilder and @SceneBuilder crashes on prior OS versions due to "unknown OS version." (136098106)

**WidgetKit**
Resolved Issues

Fixed: Rectangular complications and Watch-specific custom Live Activity views use the wrong font metrics, causing title2 and title3 to render much larger than intended and largeTitle to render much smaller than intended. Additionally, custom Live Activity views use the wrong default font (SF Pro instead of SF Compact). (135831317)