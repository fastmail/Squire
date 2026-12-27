# Changelog

All notable changes to this project will be documented in this file, starting from v2.0.0.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Pasting or inserting more than one block with the cursor in a table cell
  split the table, putting everything after the first block outside it.

## [2.4.11] - 2026-11-09

### Fixed

- Cleaning HTML could take quadratic time on a long run of whitespace-only
  inline elements.
- Link detection could take quadratic time on a long run of word characters
  separated by punctuation, such as `a.a.a.a…`.

## [2.4.10] - 2026-10-21

### Fixed

- An empty line was added at the bottom of the document more often than
  needed; it's now only added if the document doesn't end with a block.
- Links used as block-level elements were stripped when cleaning HTML.
- Dragging text next to its own position could crash and lose the text.
- `<header>` elements were stripped when cleaning HTML.
- Link detection could hang on a URL followed by a long run of punctuation.

## [2.4.9] - 2026-09-15

### Changed

- Pasting inside a pre now automatically pastes as plain text.

### Fixed

- Pasting inside a pre could fail to work if the cursor was at the end of the
  block.
- Selection events were firing too frequently in Firefox.

## [2.4.8] - 2026-06-09

### Fixed

- Infinite loop could be triggered on cut.
- Cut/copy did not always add to the clipboard.

## [2.4.7] - 2026-06-02

### Changed

- Drag and drop of text/html is now handled by Squire rather than letting the
  browser do it. This gives consistency with cut/paste operations in terms of
  cleaning and sanitising HTML.

## [2.4.6] - 2026-05-26

### Fixed

- Fix `IndexSizeError` when pressing Delete after a stale
  `squire-selection-start`/`squire-selection-end` bookmark marker was
  left in the DOM (e.g. via `setHTML`, pasted HTML, or an unpaired
  save/restore cycle). Any straggler markers are now swept on each
  bookmark read, and the range is only reconstructed when the start
  marker actually precedes the end marker in document order.

### Changed

- `styleToSemantic` now sets `font-family`, `font-size` and `color`
  via the element `style` property rather than serialising them into a
  `style` attribute string, avoiding the security risks of CSS parsing.

## [2.4.5] - 2026-05-21

### Fixed

- Fix `IndexSizeError` when pressing the right arrow at the end of a
  `<code>` block whose next sibling was an existing empty text node; a
  fresh text node is now inserted in that case so the cursor has somewhere
  to land.
- Fix `split()` throw on paste when the first-block merge walked the range
  out of the editor root. The merge step is now clamped at the root, and
  the stop-point recompute pulls the range back inside the root if a prior
  mutation pushed it out.

## [2.4.4] - 2026-05-07

### Fixed

- Fix `IndexSizeError` when pressing Enter inside an empty `<pre>` block.
- Fix `NotFoundError` from `insertBefore` when pasting content where the
  preceding delete or block-merge step moved the range out from under the
  captured split boundary.

### Changed

- `split()` now throws an explicit error when called with a `stopNode` that
  does not contain the input node, instead of recursing past the editor
  root and failing deep in the call stack.

## [2.4.3] - 2026-04-30

### Fixed

- Fixed pasting from OneNote would not choose the correct type from the clipboard.
- Image resizer now captures keyboard shortcuts so they don't bubble up to trigger other shortcuts when it is focused.
- Fixed BR was being added to root element when modifying blocks on empty document.

## [2.4.2] - 2026-01-12

### Fixed

- Fixed browser UI initiated italic formatting not handled by Squire. This
  would have been handled by the browser instead, which may have produced an
  inconsistent result.
- Fix pasting email over a text selection was not adding the `mailto:`
  protocol to the link.

## [2.4.1] - 2025-10-20

### Fixed

- Fix an issue where copying a selection in Firefox sometimes fails to put the
  whole selection on the clipboard.

## [2.4.0] - 2025-10-09

### Added

- Images can now be resized. Clicking on the image shows handles in the
  corners that can be dragged to make it larger or smaller.

### Fixed

- An input event is no longer fired when calling getHTML.
- Fix an issue where drag-dropping text could delete other text.
- Fix type signature for Editor#setKeyHandler

## [2.3.5] - 2025-08-15

### Fixed

- Don't insert replace `<br>` with `<div>` in contexts where it will create
  broken HTML that then renders differently when written back.

## [2.3.4] - 2025-07-29

### Fixed

- Fix `Enter` sometimes does not cause a new line if at the end of the block.

## [2.3.3] - 2025-05-16

### Fixed

- Fix `<BR>`s redundantly inserted into non-empty blocks.

## [2.3.2] - 2024-08-16

### Fixed

- Fix "pathChange" event not being fired on selection change.
- Fix backspace at beginning of quote was deleting the contents, not just
  removing the quote.

## [2.3.1] - 2024-07-23

### Fixed

- Fix crash extracting contents of range.

## [2.3.0] - 2024-07-18

### Fixed

- Fix text nodes sometimes incorrectly merged after delete.

### Added

- HTML copied from the editor now includes a `<!-- squire -->` comment
- The willPaste event now includes an `html` property in the details, with the
  raw HTML that is being pasted.

## [2.2.9] - 2024-07-17

### Fixed

- Fix incorrect styles can be applied after splitting at the end of inline
  formatting, blurring, and focusing again.
- Fix font info sometimes not returned even when selection within a single
  text span.

## [2.2.8] - 2024-02-21

### Fixed

- Fix some keyboard shortcuts not working on some platforms.
- Fix unable to paste text with new line on Android.

## [2.2.7] - 2024-02-21

### Fixed

- Fix handling of Japanese IME input.
- Fix willPaste event not cancelable.

## [2.2.6] - 2024-02-01

### Fixed

- Fix Firefox cursor position after paste.
- Fix keyboard handling on some Android browsers

### Added

- Add undo point for automatic list creation.

## [2.2.5] - 2023-11-08

### Fixed

- Return focus to the editor after undo/redo.

## [2.2.4] - 2023-10-24

### Fixed

- Fixed the type definition of the "setKeyHandler" method "key" parameter.

## [2.2.3] - 2023-10-09

### Fixed

- Fixed a null-deref crash that could occur when removing inline formatting.

## [2.2.2] - 2023-10-04

### Fixed

- Added a workaround for a bug in Chrome that resulted in text in the editor
  not being rendered in certain circumstances.

## [2.2.1] - 2023-10-03

### Fixed

- Fixed a bug in the exported extractRangeToClipboard fn if used in a certain
  configuration.

## [2.2.0] - 2023-10-02

### Added

- The Squire config now has support for a toPlainText function, that takes an
  HTML string and should return the plain text version of that content to be
  added to the clipboard when cutting/copying.

### Changed

- The default conversion of the HTML to plain text when cutting/copying now
  uses the same algorithm as the getSelectedText method.

## [2.1.1] - 2023-09-27

### Fixed

- If you changed inline formatting in Chrome and then hit space, the formatting
  would be lost. This is now fixed.

## [2.1.0] - 2023-09-19

### Added

- If you start a new line with "\*" then a space, Squire will now automatically
  set the format to an unordered list.
- If you start a new line with "1." then a space, Squire will now automatically
  set the format to an ordered list.

## [2.0.3] - 2023-04-20

### Fixed

- Fixed an error being thrown when you typed a URL in the middle of a text
  node. https://github.com/fastmail/Squire/issues/430

## [2.0.2] - 2023-03-20

### Changed

- Let ArrowRight key always break out of <code> if at end. It will add a
  space afterwards if needed.
- Added documentation for pasteImage event.

### Fixed

- Fix backspace can delete two characters.
- Consistently focus after calling removeAllFormatting.
- Performance improvements.

## [2.0.1] - 2023-02-14

### Changed

- Auto delink if backspacing inside auto-linked URL. This means if you make a
  mistake and backspace, you don't end up accidentally fixing the text but
  leaving the link to the wrong URL.

### Fixed

- Fix duplicate CSS created when replacing styles
- Support browsers without Selection#setBaseAndExtent API. This includes some
  older Firefox versions.

## [2.0.0] - 2023-01-23

### Added

- Builds as an ES module.

### Changed

- All code ported to Typescript and ES modules for compatibility with modern
  frontend projects and future maintainability.
- New off-the-shelf tooling for the build process and code quality assurance.
- Config option `sanitizeToDOMFragment` no longer takes an `isPaste`
  argument.
- Custom events (e.g. `pathChange`) use the browser native CustomEvent class,
  which means the custom properties (e.g. `path`) are now available on the
  `detail` property of the event object, rather than directly added to the
  event object.
- When the user pastes an image, instead of simulating drag/drop events,
  Squire now fires a custom `pasteImage` event, with a `clipboardData`
  property on the `detail`
- When there is a selection and you paste text that looks like a URL, it will
  now make the selection a link rather than replacing it with the URL text.
- In the object returned by the `getFontInfo` method, the font size property
  is now called "fontSize" instead of "size", and the font family property is
  now called "fontFamily" instead of "family". This means all properties now
  use the same name as in the CSSStyleDeclaration API.
- The `key` function for setKeyHandler now uses the same names
  (including case) as the KeyboardEvent.key property
  (https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key).
  For example, `"enter"` is now `"Enter"` and `"left"` is now `"ArrowLeft"`.

### Fixed

- Fixed iOS autocorrect/text substitution fails to activate when hitting
  "enter".
- Fixed Samsung keyboard on Android causes bizarre changes to the input,
  making it unusable.
- Fixed bug trimming insignificant trailing white space, which could result
  in some formatting actions behaving oddly.
- Fixed spaces "vanish" sometimes after deleting text.

### Removed

- Support for any version of IE.
- Support for using an iframe document as the editor, rather than just a
  normal DOM node.
- Support for using it without an HTML sanitiser - this is essential for
  security, so it's now required.
- `isInsertedHTMLSanitized` and `isSetHTMLSanitized` config options - as per
  the above, the HTML is always sanitised on insertion for security.
