Visual Basic support is currently planned for version 1.5 (hopefully) and development is underway in [this branch](https://github.com/Microsoft/WindowsTemplateStudio/tree/Issue863-VBTemplates). Progress can be tracked in [this issue](https://github.com/Microsoft/WindowsTemplateStudio/issues/863).

The high-level plan is:

- [x] Enable the ability to generate projects in VB
- [x] Enable the generation of empty versions of all projects
- [x] Merge changes to the core framework code back into dev before templates (will be in v1.3)
- [ ] Convert all existing (C#) pages
- [ ] Convert all existing (C#) features


  

Where additional help would be greatly appreciated:
- Review consistency of the generated VB code
- Feedback on improving the generated VB code
- Help to create the templates
- Test the functionality, semantics, & conventions in the generated VB code. If you "live" in VB, does the generated code look right?
  

Still to be determined:
- ~How best to keep functionality consistent between C# & VB going forward?~
- ~How to manage the C# template changes and additions that were made since the VB branch was started?~

The plan for both of these is that new work will continue in C# and then changes will be ported to VB. Scripts exist in the "_utils" folder to identify changes to existing C# templates and any templates which do not have VB versions.
