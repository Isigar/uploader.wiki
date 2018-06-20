# Setup
> config.neon
```
uploader:
    storage: doctrine
    wwwDir: %wwwDir%
    request: @http.request
    linkGenerator: @application.linkGenerator
```

{block content}

# Docs

* * *

#### Install

    composer require relisoft/uploader

#### Format settings

    time: "H-i"
    date: "d-m-Y"
    types:
        deal: App\Model\Deal
        category: App\Model\Category
        composite_product: App\Model\CompositeProduct
        product: App\Model\Product
        service: App\Model\Service

> > You can set format for time and date which you have to set in PHP format code
> > 
> > <footer class="blockquote-footer">format.neon</footer>

#### Size settings

    thumb:
        width: 256
        height: 256
        format: THUMBNAIL
    biggerThumb:
        width: 512
        height: 512
        format: THUMBNAIL

> > Each option mentioned here will be created when you upload images
> > 
> > <footer class="blockquote-footer">format.neon</footer>

#### Save settings

<pre>		 `thumb:
    folder: %wwwFolder%_%images%_%fileType%_%thumb%
    name: %actualDate%_%actualTime%_%hashName%_%ext%
    size: thumb
biggerThumb:
    folder: %wwwFolder%_%images%_%fileType%_%biggerthumb%
    name: %actualDate%_%actualTime%_%hashName%_%ext%
    size: biggerThumb
full:
    folder: %wwwFolder%_%images%_%fileType%
    name: %actualDate%_%actualTime%_%hashName%_%ext%
    size: null` 
	</pre>

##### Variables

<pre>		 `%wwwFolder%: www folder
%fileType%: file type to string
%actualDate%: actual date
%actualTime%: actual time
%hashName%: hash of file name (md5)
%ext%: ext (png,jpg etc)
_: use as glue` 
	</pre>

**Example:**  

    name: %actualDate%_%actualTime%_%hashName%_%ext%

**Result:**

<pre>		 `2018-07-01-22-00-smkdsanpokKSndsjkjds.png` 
	</pre>

**Example:**  

    folder: %wwwDir%_%images%_%fileType%_%thumb%

**Result:**

<pre>		 `/www/images/workers/thumb` 
	</pre>

> > Here you set the file type of file saving, and more precisely where to save and also its dimensions - if the null dimension will not be formatted. You can use the available values ​​to edit the name.
> > 
> > <footer class="blockquote-footer">save.neon</footer>

# Single uploader

* * *

# Multi uploader

* * *

{control dropzone} {/block} {block css} {include parent} {control dropzone:css} {/block} {block js} {include parent} {control dropzone:js} {/block}