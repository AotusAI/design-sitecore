---
name: Sitecore (MVC or headless) design rules
description: Sitecore (MVC or headless) design edit rules. Use when editing Sitecore source from Design Mode or for design changes in that stack.
trigger: manual
---
# Sitecore (MVC or headless): Design Mode edit rules

Sitecore. MVC sites: renderings are Razor views in Views/ bound to rendering items; headless (JSS, XM Cloud, Content SDK) sites render with Next.js components in src/components/ that read fields from props.fields.
Keep field helpers intact (@Html.Sitecore().Field(...) in Razor; <Text field=...>, <RichText>, <Image> from the JSS SDK) so the Experience Editor and Pages stay editable.
Field values, renderings on a page and placeholders are content: change them in the Sitecore editor, never in code. New fields need a template change in Sitecore (serialized items in the repo when the project uses Sitecore CLI serialization).
