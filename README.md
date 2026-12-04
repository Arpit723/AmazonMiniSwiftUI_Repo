# AmazonMiniSwiftUI

A minimal shopping app for iOS built with **SwiftUI**, **MVVM** and **Swift 6 strict concurrency** — auth, product browsing with search & sort, cart & checkout, order history, profile & settings. Product data comes from the public [DummyJSON](https://dummyjson.com) mock API.

<p>
  <img src="screenshots/amazon-mini-1.png" width="250" alt="Product listing with search, sort and category filters">
  &nbsp;
  <img src="screenshots/amazon-mini-2.png" width="250" alt="Product detail with price, rating, reviews and quantity picker">
  &nbsp;
  <img src="screenshots/amazon-mini-3.png" width="250" alt="Cart with quantity steppers, subtotal and checkout">
</p>
<p align="center">
  <em>Product listing · Product detail · Cart &amp; checkout</em>
</p>

## Features

- **Authentication** — login and signup with field-level validation (`AuthValidator`); session and profile data are mirrored locally in the **Keychain**, because the DummyJSON demo API does not persist writes.
- **Product browsing** — paginated product listing (`limit`/`skip`), full-text **search** (`/products/search?q=`), **sorting** options, and a detail screen with price, discount, star rating, customer reviews and a quantity stepper.
- **Cart & checkout** — live cart badge in the toolbar, per-row quantity steppers, running subtotal, and a checkout flow with a deterministic mock **PaymentService** (a demo checkout always succeeds for a payable cart).
- **Orders** — order history and order detail screens, backed by a local `OrderStore`.
- **Profile & settings** — profile view plus Settings and About screens.

## Architecture

MVVM with modern Swift Concurrency throughout:

- **Views** are plain SwiftUI; state comes from `@MainActor @Observable` view models injected via `.environment(_:)` — no Combine, no observable objects.
- **Services** (`ProductService`, `CartService`, `PaymentService`, `AuthService`, `OrderStore`) are `Sendable`, `async/await`, throwing types.
- **Models** are `Codable` + `Sendable` structs.
- **Design system** — reusable components live in `Core/DesignSystem/`: `PriceText`, `DiscountPriceView`, `RemoteImage`, `PrimaryButton`, `QuantityStepper`, `StarRatingView`, `TagChip`, `AuthInputField`, `BackButton`, plus the shared tokens in `DesignTokens.swift`.

```
AmazonMiniSwiftUI/
├── Core/
│   ├── DesignSystem/        # Reusable UI components & design tokens
│   └── KeychainStore.swift  # Keychain-backed local storage
├── Screens/
│   ├── Auth/                # Login, signup, validation, session
│   ├── Product/             # List (search/sort/pagination), detail
│   ├── Cart/                # Cart, checkout, mock payments
│   ├── Orders/              # Order history & detail
│   ├── Profile/
│   └── Settings/            # Settings & About
└── RootView.swift
```

## Requirements

- **Xcode 16.5+** (ships the iOS 18.5 SDK) — the deployment target is **iOS 18.5**
- **Swift 6** with `SWIFT_STRICT_CONCURRENCY = complete`
- An iOS 18.5+ simulator or device

## Getting started

```bash
git clone https://github.com/Arpit723/AmazonMiniSwiftUI_Repo.git
cd AmazonMiniSwiftUI_Repo/AmazonMiniSwiftUI
open AmazonMiniSwiftUI.xcodeproj
```

Select the **AmazonMiniSwiftUI** scheme and an iPhone 16 simulator, then press <kbd>⌘R</kbd>. Or build from the command line:

```bash
xcodebuild build -scheme AmazonMiniSwiftUI -destination 'platform=iOS Simulator,name=iPhone 16' -configuration Debug
```

## Testing

Unit tests cover auth (`AuthServiceTests`, `AuthValidatorTests`, `AuthViewModelProfileTests`), the cart (`CartViewModelTests`) and payments (`PaymentServiceTests`), with network calls stubbed via `MockURLProtocol`:

```bash
xcodebuild test -scheme AmazonMiniSwiftUI -destination 'platform=iOS Simulator,name=iPhone 16'
```

## Notes

- Product data is served by [DummyJSON](https://dummyjson.com) — a free fake REST API for prototyping. It does not persist writes, so cart/orders live on-device.
- Payments are simulated: no real money moves, no real payment SDK is involved.
- Conventions for working in this repo are documented in [AGENTS.md](AGENTS.md).
