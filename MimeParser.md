## About

Provides a two-way mapping of file extensions to mime types and mime types to file extensions.

## Namespace

```text
Loby.AspNetCore.Tools
```

## Map mime type to file extension

For mapping mime types to file extensions there is two functions.

```csharp 

string ToExtension(string mimeType);
string ToExtension(string mimeType, string defaultExtension);

```

The `ToExtension(string mimeType)`, only requires one string parameter. If it can't find a suitable file extension for mime, will return an empty string. 

see the below sample:

```csharp

string pdfMimeType = "application/pdf";

string pdfExtension = MimeParser.ToExtension(pdfMimeType);

```

The `ToExtension(string mimeType, string defaultExtension)`, requires two parameters. If it can't find a suitable file extension for mime, will return the specified `defaultExtension`.

see the below sample:

```csharp

string pdfMimeType = "application/pdf";
string defaultMimeType = "application/octet-stream";

string pdfExtension = MimeParser.ToExtension(pdfMimeType, defaultMimeType);

```