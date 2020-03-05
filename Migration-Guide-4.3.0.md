This guide discusses migration from JODConverter version 4.2.4 to version 4.3.0

## Background

All the jodconverter modules have now their own base package name, in order to fix #178. This means that you'll have to refactor all the imports that cannot be resolve anymore. The best way to do that is to remove the old import and to allow the IDE you are working with to resolve the new import.

Example:
The class: `org.jodconverter.LocalConverter` is now `org.jodconverter.local.LocalConverter`

Deprecated class have been removed:
* `org.jodconverter.filter.text.PageCounterFilter`. Please use `org.jodconverter.local.filter.PagesCounterFilter`
* `org.jodconverter.filter.text.PageSelectorFilter`. Please use `org.jodconverter.local.filter.PagesSelectorFilter`
* `org.jodconverter.office.LocalOfficeUtils#closeQuietly`. Please use `org.jodconverter.core.office.OfficeUtils#closeQuietly`

