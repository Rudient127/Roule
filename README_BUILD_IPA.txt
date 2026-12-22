RYU AI — ATLANTIC ROULETTE (iOS UNSIGNED IPA BUILDER)
Credit & Copyright: @Rudient

CACH BUILD FILE .IPA CHUAN ARM64 MIEN PHI KHONG CAN MACBOOK (2 PHUT):
1. Tao 1 repo moi (Public hoac Private deu duoc) tren GitHub (github.com).
2. Giai nen file zip nay va upload toan bo thu muc (bao gom ca thu muc an .github/workflows/build-ipa.yml) len repo do.
3. Vao tab "Actions" tren GitHub -> chon "Build Unsigned IPA (Ryu AI)" -> bam "Run workflow".
4. Cho ~2 phut de may macOS cua GitHub build xong -> keo xuong muc Artifacts tai file "RyuAI_AtlanticRoulette_Unsigned.ipa".
5. Dung ESign / Scarlet / Sideloadly / AltStore / TrollStore tu ky va cai thang len iPhone.

NEU BAN CO SAN MACBOOK + XCODE:
  brew install xcodegen
  xcodegen generate
  xcodebuild -project RyuAI.xcodeproj -scheme RyuAI -configuration Release -sdk iphoneos -arch arm64 CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" CONFIGURATION_BUILD_DIR="$PWD/build/Release-iphoneos" build
  mkdir -p Payload && cp -R build/Release-iphoneos/RyuAI.app Payload/ && zip -r RyuAI_AtlanticRoulette_Unsigned.ipa Payload
