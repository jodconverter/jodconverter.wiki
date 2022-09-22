This guide discusses migration from JODConverter version 4.4.3 to version 4.4.4

## Security improvements

The default `UpdateDocMode` when loading a document was changed from `QuietUpdate` to `NoUpdate`. See [here](https://buer.haus/2019/10/18/a-tale-of-exploitation-in-spreadsheet-file-conversions/) for an explanation. If you still want to use the old `QuietUpdateMode`, you have to set the new `useUnsafeQuietUpdate` option when builder a `LocalConverter`:

```java
LocalConverter.builder()
  .officeManager(officeManager)
  .useUnsafeQuietUpdate(false)
  .build()
  .convert(SOURCE_FILE)
  .to(TARGET_FILE)
  .execute();
```

Note that all the integration tests of the project succeeded using the `NoUpdate` mode.