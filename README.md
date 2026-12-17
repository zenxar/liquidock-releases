# liquidock-releases

this repository is only for the RELEASES of Liquidock, Liquidock is NOT open source, there is not any source files in this repository.

## Releasing an update (Sparkle)

1. In Xcode: Product → Archive, then Distribute App → Direct Distribution (Developer ID, notarized).
   Make sure `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` are bumped first.
2. Create the DMG from the exported `Liquidock.app` and notarize + staple it:

   One-time setup (store notarization credentials in the keychain):
   ```
   xcrun notarytool store-credentials "Liquidock" \
     --apple-id asiahhafizhah2005@gmail.com \
     --team-id 3QXH45ZXWR
   ```
   Then:
   ```
   hdiutil create -volname "Liquidock" -srcfolder Liquidock.app -ov -format UDZO Liquidock.dmg
   xcrun notarytool submit Liquidock.dmg --keychain-profile "Liquidock" --wait
   xcrun stapler staple Liquidock.dmg
   ```
3. Sign the DMG for Sparkle (same EdDSA key as DockFolders, stored in the login keychain):
   ```
   "$HOME/Library/Developer/Xcode/DerivedData/DockFolders-*/SourcePackages/artifacts/sparkle/Sparkle/bin/sign_update" Liquidock.dmg
   ```
   This prints `sparkle:edSignature="..." length="..."`.
4. Create a GitHub release tagged `vX.Y.Z` and upload `Liquidock.dmg`.
5. Add an `<item>` to `appcast.xml` (see the template below), commit and push `main`.

### appcast item template

```xml
<item>
  <title>Liquidock 1.0.2</title>
  <pubDate>Thu, 18 Dec 2026 12:00:00 +0000</pubDate>
  <sparkle:version>102</sparkle:version>
  <sparkle:shortVersionString>1.0.2</sparkle:shortVersionString>
  <sparkle:minimumSystemVersion>14.0</sparkle:minimumSystemVersion>
  <description><![CDATA[<h2>What's new</h2><ul><li>…</li></ul>]]></description>
  <enclosure url="https://github.com/zenxar/liquidock-releases/releases/download/v1.0.2/Liquidock.dmg"
             sparkle:edSignature="…" length="…" type="application/octet-stream"/>
</item>
```

`sparkle:version` is the build number (`CURRENT_PROJECT_VERSION`), `sparkle:shortVersionString` is the marketing version.
