---
name: swift-prototype-visual-choice-gallery
description: Present SwiftUI design alternatives for visual review using native rendered screenshots and a browser-based choice and feedback gallery. Use when comparing SwiftUI UI proposals rather than implementing an already chosen design.
---

# Swift Prototype Visual Choice Gallery Implementation Ideas

A lightweight way to review SwiftUI alternatives without rebuilding and launching the full app for each one. Adapt these ideas to the project; they are not a required framework.

## Render native SwiftUI views from a command-line executable

On macOS, a small disposable Swift executable can render real SwiftUI views to PNG. Reuse the project's design-system components, fonts, colors and assets alongside sample state, without initializing game logic, persistence, or networking.

```swift
import AppKit
import SwiftUI

@main
struct RenderProposals {
    @MainActor static func main() throws {
        let directory = URL(fileURLWithPath: CommandLine.arguments[1], isDirectory: true)
        try FileManager.default.createDirectory(at: directory, withIntermediateDirectories: true)

        try capture(
            Text("Example proposal")
                .padding(24)
                .frame(width: 420)
                .background(Color(nsColor: .windowBackgroundColor))
                .environment(\.colorScheme, .light),
            to: directory.appendingPathComponent("option-a.png")
        )
    }

    @MainActor static func capture<V: View>(_ view: V, to url: URL) throws {
        let renderer = ImageRenderer(content: view.fixedSize(horizontal: true, vertical: true))
        renderer.scale = 2
        guard let image = renderer.cgImage,
              let png = NSBitmapImageRep(cgImage: image).representation(using: .png, properties: [:])
        else { fatalError("Unable to render \(url.lastPathComponent)") }
        try png.write(to: url)
    }
}
```

```sh
xcrun swiftc -parse-as-library RenderProposals.swift -o /tmp/render-proposals
/tmp/render-proposals screenshots
```

Set the relevant viewport, accent color and environment explicitly so variants are comparable. For scroll views or layouts that expand to fill their container, use explicit dimensions rather than relying on ideal size. A macOS render is not a faithful iOS or visionOS preview of platform-specific controls. For those or views relying on native platform surfaces that ImageRenderer cannot capture, prefer screenshots from the actual target.

### Reusing a project's built components

An executable can compile a few existing standalone view source files and import/link their already-built dependencies. Look in the existing Xcode build products rather than copying a whole design system into mock code. For example, when a module is available as a Swift module plus an object file:

```sh
xcrun swiftc -parse-as-library -target "$TARGET" \
  -I "$PRODUCTS" "$PRODUCTS/DesignSystem.o" \
  ExistingView.swift RenderProposals.swift -o /tmp/render-proposals
```

Adapt flags and linking to the actual artifacts (object, library, framework, module search path, architecture and deployment target). Use the normal project build workflow if the required products are missing. For objects built with coverage instrumentation, matching `-profile-generate` and setting `LLVM_PROFILE_FILE` to a temporary path may be necessary.

If a SwiftPM source file expects the generated `Bundle.module` accessor and is being compiled directly outside its package, a prototype-only shim can locate the actual built resource bundle:

```swift
extension Bundle {
    static var module: Bundle {
        Bundle(url: URL(fileURLWithPath:
            ProcessInfo.processInfo.environment["PROTOTYPE_RESOURCE_BUNDLE"]!))!
    }
}
```

Set that environment variable to the built package resource bundle's path before running. Only use this shim when compiling source outside its original module; imported packages should retain their original resource accessor. If it is simpler, load sample images directly from known asset files.

## Make the screenshots a choice gallery

An ordinary HTML file alongside individual PNGs is enough; no server or frontend framework is needed for a local review. Group by **design question**, then lay out alternatives next to each other. Give each a stable ID, descriptive label, actual native screenshot and a radio choice. Offer click-to-enlarge (a dialog or a link to the full-size image) because scaled thumbnails can obscure typography and spacing. Use the same data and dimensions unless the difference itself is being evaluated.

Minimal example:

```html
<style>
  .options { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr)); gap: 16px; }
  .options img { display: block; width: 100%; height: auto; }
</style>
<section data-question="layout">
  <h2>Settings layout</h2>
  <div class="options">
    <article>
      <label><input type="radio" name="layout" value="a"> A — Compact</label>
      <a href="screenshots/option-a.png" target="_blank"><img src="screenshots/option-a.png" alt="Compact layout"></a>
    </article>
    <article>
      <label><input type="radio" name="layout" value="b"> B — Spacious</label>
      <a href="screenshots/option-b.png" target="_blank"><img src="screenshots/option-b.png" alt="Spacious layout"></a>
    </article>
  </div>
  <textarea aria-label="Layout feedback" placeholder="What would you change?"></textarea>
</section>
```

For multiple questions, make a **Copy feedback** or **Download feedback** button that produces a plain-text summary of selected IDs and their associated notes. This is more useful than asking the reviewer to remember which screenshots they preferred. Optional localStorage can preserve selections and notes on reload; namespace by gallery and handle unavailable storage or clipboard access (especially on file URLs). Provide a selectable text summary as fallback.

In later rounds, retain accepted decisions and show only remaining choices or changed designs, with a final review of representative combinations. Use dropdowns or tabs for independent dimensions (e.g. theme or game state) rather than a wall of every possible combination. If interaction itself is under review, a small clearly labelled browser behavior demo can complement the native screenshots; it is not proof of native behavior.

## Keep it cheap

Render sources, command, gallery HTML and PNGs can live together in a disposable output directory. Generate the gallery from a shared list of variant IDs if there are many images. Open the page and check screenshot paths, visual quality and feedback export before handing it over. Keep the accepted decisions and production changes; do not turn this prototype into a maintained rendering framework.
