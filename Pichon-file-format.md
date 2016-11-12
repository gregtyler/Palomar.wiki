Palomar files are formatted as a series of headers, then a title, and finally a markdown document.

The headers are formatted as a identifying string, a colon and then the value. They must be a single line. They are then separated by two new lines from the title, and by two more new lines from the document body.

## Headers
Header | Required? | Notes
------ | --------- | -----
Published | Y | Publication date in ISO-8601
Author | Y | The author's name with their email address in chevrons
Standfirst | N | Used on other pages to explain the contents of the article

## Example format
```
Published: 2014-12-01T22:12:15.000Z
Author: Joanna Harding <jharding@hotmail.com>
Standfirst: An introductory line to tell readers what the article is about

The title of the article

The body of the article. Anything beyond here is part of the body.

It should be written in Markdown, with images and links supported
```

## Images
As well as normal markdown images, you can use the title to specify how an image should be laid out by using one of "left", "right", "centre" or "full".

```
![Alt text for image](/url.png ":left Here's the caption.")
```

"Left" and "right" will float images to either side. "Centre" will centre-align them. "Full" will make the image fill the whole width of the page, breaking out of the normal width of the article.