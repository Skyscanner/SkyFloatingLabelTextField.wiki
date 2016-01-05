Welcome to the SkyWatermarkedTextField wiki!

###Steps to Open Source

####Phase 1 - Basic version
- Code complete :)
- Only essential classes & functions are public, everything else private
- Create podfile & add to Cocoapods
- Create example project exercising the component with all modifications
- Add basic documentation based on this example
- Add trivial / basic unit tests
- Proxy UItextField delegate methods (make sure they're all relayed correctly)
- Improve naming (e.g. rename deselected title)
- Public classes & methods to have Swift inline documentation
- **Done** SkyNaming? Float label?: 
  - it will be SkyFloatingLabelTextField
- Rename tooltipVisible to a better name?
- Examples
  - "Showcase" example
  - "Basic" example
  - Programmatically creating text fields
  - Custom textbox & line
  - Animated highlited
  - Use a swift pod in TripGun

####Phase 2 - Ready for release
- Use component in TripGun instead of the old one (via podfile)
- Icon: extend support to images on the left side as well? 
  - Change default icon to be open source & make this icon configurable?
  - Support UIView to be on the left hand side?
- Carthage support
- Code coverage badge
- Increase code coverage (if needed)
- Add to Cocoa Controls (or check if this automatically happens)
- License badge(s)
- Allow extending / modifying the control by overriding certain methods. Document these methods.
- Add contribution guide
- Polish documentation
- Create blogpost draft for release
- Jazzy documentation?? (a question)