# Feature Requests

* DirectoryInfo and FileInfo abstractions to make working with paths easier.
 * Implicit conversions to string and from string could be handy.
 * typed operator + would be good, can't add two files but can add directory + file or directory + string
 * `var artifactDir = buildDir.Parent.SubDir("artifacts");`
 * `SubDir` and `File` methods should take multiple parameters: `folder1.File("folder2","fileName.ext")`
 * a method like SubDir could take an extra parameter, like `bool create`
 * `fileInfos.Select(f => f.FullName)` could be `filePaths.Cast<string>()`
 * In addition to `EnumerateFiles` there could be `EnumerateFileNames`
* Some kind of IDisposable wrapper for temporarily setting environment variables
 * Or maybe there is something that can be done with a Process?
* Shorter version of `Environment.GetEnvironmentVariable` would be nice
 * A default parameter would be cool: `GetEnv("VERSION_SUFFIX","-adhoc")` or just `GetEnv("VERSION_SUFFIX")??"-adhoc"`
* Shorter version of `(T)Enum.Parse(typeof(T), text, true)` also a nullable variant
* Can `ElementAt` be shortened somehow?
* Glob searches for path using multiple `**` and `*` and other things like `?`
* Some kind of static method wrapper to allow use of var with a lambda (maybe some other trick?)
 * `var doIt = _f(int a,string b => "meh");` and I think I have seen this before somewhere...
* IEnumerable helpers
 * Concat single item (gotta be some other way!)
 * easily create collections, even when the parameter may be null `MakeList(stuff)` vs `new List<>(stuff ?? Enumerable.Empty<>())`
 * ForEach without needing it to be a list, `foreach(var thing in stuff) doIt(thing);` vs `stuff.ForEach(thing => doIt(thing));` or even `stuff.ForEach(doIt);`
* `string.IsNullOrWhiteSpace(ci) ? new[] { "unit", "component", "pack" } : new[] { "unit", "component", "accept", "pack" }` can be less redundant
 * `new[] { "unit", "component" }.ConcatIf(string.IsNullOrWhiteSpace(ci), "accept").Concat("pack")`
 * `ConcatIf` could have a Func<bool> version as well
* Some anonymous/dynamic type helpers could be handy
* Creating or deleting a directory/file sometimes requires waiting
 * Could be nice to have a special overload on DirectoryInfo/DirectoryPath for example to allow for a max wait time, or polling to see if the deed is done
 * A `.Delete` that does not throw would be good
 * `folders.ForEach(d => d.Delete(wait: false)); folders.WaitAll(d => !d.Exists);` or something equally horrible could be handy. `folders.DeleteAll(recursive: true)` could be better though
* A copy method for paths could be neat, instead of `File.Copy(a,b)` it could be `a.CopyTo(b)`
* A simple helper to read things or write things to `*AssemblyInfo.cs`, maybe better in Bau, maybe not...
* `String.Join(",",stuff)` or `stuff.Join(",")`, probably not worth it
* String extensions like `.ToDirectoryInfo`