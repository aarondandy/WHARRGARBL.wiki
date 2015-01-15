# Feature Requests

* DirectoryInfo and FileInfo abstractions to make working with paths easier.
 * Implicit conversions to string and from string could be handy.
* Some kind of IDisposable wrapper for temporarily setting environment variables
 * Or maybe there is something that can be done with a Process?
* Glob searches for path using multiple `**` and `*` and other things like `?`
* Some kind of static method wrapper to allow use of var with a lambda (maybe some other trick?)
* IEnumerable helpers
 * Concat single item (gotta be some other way!)
 * easily create collections, even when the parameter may be null `CreateList(stuff)` vs `new List<>(stuff ?? Enumerable.Empty<>())`