# XD Loadly

XD Loadly is a Windows desktop app for managing iOS apps and installing IPA packages. It includes IPA inspection, signing with Apple developer certificates, device management over USB, and an app library. The desktop shell is built with Rust and Tauri; the UI uses React and the device/signing service uses Go.

## Build on Windows

Prerequisites: Rust stable with the MSVC toolchain, Visual Studio Build Tools with the C++ workload, Go 1.25 or newer, Node.js 20 or newer, and pnpm 9 or newer.

```powershell
pnpm install
pnpm approve-builds
pnpm tauri build
```

The Windows installer and portable packages are produced under `src-tauri/target/release/bundle`.

## Attribution and licenses

XD Loadly is adapted from [iPAGet](https://github.com/ipaget/ipaget) by the iPAGet contributors and is distributed under the same CC BY-NC-SA 4.0 license. The original license is included in `LICENSE`; modified files remain subject to its attribution and share-alike terms. This license does not permit commercial use.

The interface design process follows [unslop](https://github.com/heydamir/unslop), created by Damir Sokolovsky (@heydamir), licensed under CC BY 4.0.

The app is not affiliated with Apple. Installing apps on iPhone requires valid signing and provisioning assets accepted by iOS.