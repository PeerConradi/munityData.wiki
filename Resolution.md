## Create a new Resolution

In this guide we are using the namespaces: ```#using MUNity.Models.Resolution``` and ```#using MUNity.Extensions.ResolutionExtensions```.

### Create new resolution

To create a new Resolution you just need to call the constructor. It will generate a new Id from Guid.

```C#
var myResolution = new Resolution();
```

### Set Document Information

```C#
// The Topic should be displayed inside the header of the reader.
myResolution.Header.Topic = "Display Topic";
// The name is a human readable form to identify a resolution
myResolution.Header.Name = "RES GA.20.1";
// The fullName is the same as the name but fully written.
// Name and FullName are not requiered but are helpful properties to organize your documents.
myResolution.Header.FullName = "Resolution General-Assembly 2020.1";
myResolution.Header.Submitter = "Germany";
myResolution.Header.Supporters.Add("France");
myResolution.Header.Supporters.Add("Poland");
```

Changing any of the Header properties (except Supporters) will fire the PropertyChanged event.

## Preamble

The preamble contains a List of PreambleParagraphs. The preamble paragraphs cannot have sub paragraphs.

### Create a Preamble Paragraph

```C#
var newParagraph = myResolution.CreatePreambleParagraph();
```

### Add a comment to to preamble paragraph

```C#
var comment = new Comment();
newParagraph.Comments.Add(comment);
```

### Get all preamble paragraphs

```C#
var paragraphs = resolution.Preamble.Paragraphs;
```

## Operative Section

### Create new operative paragraph

```C#
var operativeParagraph = resolution.OperativeSection.CreateOperativeParagraph();
```

