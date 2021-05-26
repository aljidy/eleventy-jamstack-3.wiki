# Contents:
- [Section 1 - Add Netlify CMS for your 11ty site](#section-1---add-netlify-cms-for-your-11ty-site)
  - [IMPORTANT: Couple of 11ty Gotchas](#important-couple-of-11ty-gotchas)
  - [Add CMS](#add-cms)
   - [admin/index.html](#adminindexhtml)
   - [admin/config.yml](#adminconfigyml)
  - [Checking everything works at this point](#checking-everything-works-at-this-point)
     - [Checking with NPM](#checking-with-npm)
     - [Checking without NPM](#checking-without-npm)
       - [Expected Errors](#expected-errors)
  - [Filling out the rest of the `admin/config.yml`](#filling-out-the-rest-of-the-adminconfigyml)
   - [Adding image support](#adding-image-support)
     - [Checking everything works here](#checking-everything-works-here)
   - [Adding a collection to organise groups of pages](#adding-a-collection-to-organise-groups-of-pages)
     - [Differences to docs (#` - **`)](#differences-to-docs----)
     - [Checking everything works still](#checking-everything-works-still)
  - [Add Authentication](#add-authentication)
   - [Important points:](#important-points)
  - [Adding the Identity Widget](#adding-the-identity-widget)
  - [Adding content via the CMS](#adding-content-via-the-cms)
   - [So where is the blog/post we just wrote stored?](#so-where-is-the-blog/post-we-just-wrote-stored?)
   - [Where's the page?](#where's-the-page?)
- [Section 2 - Displaying the correct content from Netlify CMS and more](#section-2---displaying-the-correct-content-from-netlify-cms-and-more)
  - [Adding the fields from CMS into our blog template page](#adding-the-fields-from-cms-into-our-blog-template-page)
   - [What's going on here?](#whats-going-on-here?)
   - [Where's the layout for this then?](#wheres-the-layout-for-this-then?)
   - [Showing data from our fields in our templates](#showing-data-from-our-fields-in-our-templates)
     - [Adding the rating into the template](#adding-the-rating-into-the-template)
     - [Adding the image](#adding-the-image)
     - [Checking it all works](#checking-it-all-works)
  - [Creating a list of all blog posts (#collection posts) to our site](#creating-a-list-of-all-blog-posts-(#collection-posts)-to-our-site)
   - [Add a page to contain all posts](#add-a-page-to-contain-all-posts)
   - [Add HTML onto the page](#add-html-onto-the-page)
   - [Adding a list of posts onto the page](#adding-a-list-of-posts-onto-the-page)


# Section 1 - Add Netlify CMS for your 11ty site

The docs will tell you to do almost everything - [Docs link](https://www.netlifycms.org/docs/add-to-your-site/) but there's a couple bits that are left out.

## IMPORTANT: Couple of 11ty Gotchas

In your 11ty config JS file `.eleventy.js`:

- find the `templateFormats` array (you can `control + f`/ `cmd +f` for this)
  - After the last entry in the list (this should be `liquid`), add in a comma and a new entry of `"yml"`.
  - Should look something like this: (**formatting isn't important**)

  ```js
          templateFormats: [
            "md",
            "njk",
            "html",
            "liquid",
            "yml"
        ],
  ```

---


## Add CMS

First thing we'll need is to add a folder to contain, the config for Netlify CMS and the admin page (so we can add new CMS content using the UI).

- Add a folder called `admin` into the root/top directory of your project (so that it appears next to your `posts` folder or the `.eleventy.js` file)
- Inside this folder you'll need:
  - an `index.html` for our CMS Ui
  - `config.yml` so we can connect git gateway to our CMS page so that it can push content for us when we create a new entry in the CMS

### admin/index.html

Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#app-file-structure), it should contain:

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Content Manager</title>
</head>
<body>
  <!-- Include the script that builds the page and powers Netlify CMS -->
  <script src="https://unpkg.com/netlify-cms@^2.0.0/dist/netlify-cms.js"></script>
</body>
</html>
```

### admin/config.yml

Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#app-file-structure), it should contain:

```yaml
backend:
  name: git-gateway
  branch: master # Branch to update (optional; defaults to master)
```  

**Make sure to change the branch value from master to main if that's what branch Netlify is listening to**
(you can find it in your site settings under the deploy section, should be under this URL `https://app.netlify.com/sites/YOUR-SITE-NAME/settings/deploys`, where `YOUR-SITE-NAME` is something like `eloquent-wescoff-de8cf2`


### Checking everything works at this point

#### Checking with NPM

If you've got your `npm` commands working, you can check this works by:

- Running `npm start watch`
- Checking you have an `admin` folder under the generated `_site` folder with two files:
  - `_site/admin/index.html`
  - `_site/admin/config.yml`
  - These should have the same contents as what we specified earlier
- You can then navigate to the site running locally and check you see something at `/admin` at the `http://localhost:8080/admin`
- **You will see errors but that's fine, we just need to add more bits to the `admin/config.yml` file**

*This is a good time to commit and push if you would like to*

#### Checking without NPM

- Commit and push your code up so that it's deployed to Netlify
  - If anything was missed out in the previous steps, we might get an issue so good to check the deploy works fine. You can see these at: `https://app.netlify.com/sites/YOUR_SITE_NAME/deploys`
    - You just need to check the status of the most recent deploy (some commit message that you pushed) turns green with the `published` status - *You will probably need to refresh this page a couple times to see it change*
- You can then navigate to the site running locally and check you see something at `/admin` at the `http://localhost:8080/admin`
- **You will see errors but that's fine, we just need to add more bits to the `admin/config.yml` file**


##### Expected Errors

If the `config.yml` is filled in correctly you should see something like:

```
Error loading the CMS configuration

Config Errors:
config should have required property 'media_folder'
config should have required property 'media_library'
config should match some schema in anyOf
config should have required property 'collections'

Check your config.yml file.
```

**Nice job!** 👌 Now to swat them away

-----

## Filling out the rest of the `admin/config.yml`

**Note: Remember that the indenting/spaces at the start of the line are important in YAML (.yml) files so it's good to keep an eye out for that.**

This part is taken from the ["**Media and Public Folders**" section of the docs](https://www.netlifycms.org/docs/add-to-your-site/#media-and-public-folders) if you're following along.

### Adding image support

Netlify CMS makes it easy to upload images to our site and display them in the pages created by the CMS.

In the `admin/config.yml` file, add in: (*without indenting*)

```yaml
# These lines should *not* be indented
media_folder: "_site/images/uploads"
public_folder: "/images/uploads"
```

#### Checking everything works here

Similarly to the last step, it's good idea to check that this has been added correctly.
Visit your `/admin` page on your site again (either locally or on Netlify) and you should see that it won't be asking for `media_folder` or `media_library` anymore, these errors will disappear:

```
config should have required property 'media_folder'
config should have required property 'media_library'
```

----


### Adding a collection to organise groups of pages

Netlify CMS sorts each collection of pages/content in discrete sections called `collections`, we're going to go with the simple example of blog posts to follow the [**collections** section of the docs](https://www.netlifycms.org/docs/add-to-your-site/#collections).

- In your `admin/config.yml` file add this *with the indentation*:

**Note, this varies *slightly* from the docs, the differences will be explain below**

```yaml
collections:
  - name: "blog" # Used in routes, e.g., /admin/collections/blog
    label: "Blog" # Used in the UI
    folder: "blog" # The path to the folder where the documents are stored  - **
    create: true # Allow users to create new documents in this collection
    slug: "{{slug}}" # Filename template, e.g., YYYY-MM-DD-title.md - **
    fields: # The fields for each document, usually in front matter
      - {label: "Layout", name: "layout", widget: "hidden", default: "layouts/post.njk"} # -** can use blog template alias optionally if you set it up previously 
      - {label: "Tags", name: "tags", widget: "hidden", default: "blog"}  # - ** - This is optional
      - {label: "Title", name: "title", widget: "string"}
      - {label: "Publish Date", name: "date", widget: "datetime"}
      - {label: "Featured Image", name: "thumbnail", widget: "image"}
      - {label: "Rating (scale of 1-5)", name: "rating", widget: "number"}
      - {label: "Body", name: "body", widget: "markdown"}
```

All theses fields are explained well in the docs, [strongly suggest you check there for what each of these properties do](https://www.netlifycms.org/docs/add-to-your-site/#collections) but the ones marked with ` - **`, I changed for the following reasons

#### Differences to docs (` - **`)

You can see in the code above a couple of properties were add/changed from their values in the docs.

- `folder: "blog"` rather than `folder: "_posts/blog"`

The folder is used for the URL so this changes our posts to have this nicer shorter urls like so:

`....netlify.app/blog/2021-02-23-first_blog_post/`

instead of

`....netlify.app/_posts/blog/2021-02-23-first_blog_post/`.

Also means our folder structure is simpler too.

**You can keep it using the other way if you would prefer**

----

- `slug: "{{slug}}"` rather than `slug: "{{year}}-{{month}}-{{day}}-{{slug}}"`

So this `slug:` needs to be unique and is used for the filenames which will contain these posts. They are also used for URLs so the page urls end looking like:

`....netlify.app/blog/first_blog_post/`

instead of:

`....netlify.app/blog/2021-02-23-first_blog_post/`

*Note: `{{slug}}` is the url-safe version of the post's `title` (e.g. replaces spaces with _s etc.)*


---

- Added a new field for the posts, `      - {label: "Tags", name: "tags", widget: "hidden", default: "blog"}`


This will just add the `tags: blog` field to each post. This wasn't covered in the lesson but this allows us to reference all of these posts as a collective, more on this later.


#### Checking everything works still

Similarly to before, it's good idea to check that this has been added correctly.
Visit your `/admin` page on your site again (either locally or on Netlify) and you should see that it won't be asking for `collections` anymore and you should be shown a page that says **Netlify CMS** now.

Brilliant, now we just need to add an authentication solution so we can log in to the admin area of the site!

---

## Add Authentication

 Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#authentication), we need to add an authentication solution so that we can access the CMS Ui/admin section of our site (we don't want just anyone to be able to get in).

You can find all these settings at `https://app.netlify.com/sites/YOUR_SITE_NAME/settings/identity`

Steps from the docs:

> From your site dashboard on Netlify:
>
> 1. Go to Settings > Identity, and select Enable Identity service.
> 2. Under Registration preferences, select Open or Invite only. In most cases, you want only invited users to access your CMS, but if you're just experimenting, you can leave it open for convenience.
> 3. If you'd like to allow one-click login with services like Google and GitHub, check the boxes next to the services you'd like to use, under External providers.
> 4. Scroll down to Services > Git Gateway, and click Enable Git Gateway. This authenticates with your Git host and generates an API access token. In this case, we're leaving the Roles field blank, which means any logged in user may access the CMS. For information on changing this, check the Netlify Identity documentation.


### Important points:

- Enabling external providers allows you to add login accounts more easily
- Git Gatway allows Netlify CMS to commit code (the CMS content/posts/pages) on your behalf


## Adding the Identity Widget

So we've set up the config for Authentication, we need to enable the frontend to talk to the backend.
Netlify has made this easy for us, we just need to drop some JS into a couple pages.

The JS tag - `  <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>`

- Add the JS script tag to the head of your `admin/index.html` page, the HTML will probably end up looking like this:

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Content Manager</title>
  <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>
</head>
<body>
  <!-- Include the script that builds the page and powers Netlify CMS -->
  <script src="https://unpkg.com/netlify-cms@^2.0.0/dist/netlify-cms.js"></script>
</body>
</html>
```

- Add the JS script to the head tag of your base template so the identity widget is include everywhere
  - This layout/template is found `_includes/layouts/base.njk`, it serves as the base template for every page on your site


- We also need to add a bit of javascript to just before the `</body>` on the base template page(`_includes/layouts/base.njk`) to handle what happens once our external provider authenticates us (it will redirect us to the `/admin` page)
  -  The reason why it's placed towards the bottom of the page (rather than in the `head`), is so that it doesn't slow down the loading of any other resources on the page ([read more here if this is interesting](https://www.searchenginejournal.com/identify-reduce-render-blocking-resources/316365/))

  
```js
<script>
  if (window.netlifyIdentity) {
    window.netlifyIdentity.on("init", user => {
      if (!user) {
        window.netlifyIdentity.on("login", () => {
          document.location.href = "/admin/";
        });
      }
    });
  }
</script>
```

So that's all the setup, now to add some content and test everything works!

## Adding content via the CMS

**We'll need to be running on the Netlify site for this so make sure you've committed and pushed all your changes**

- Navigate to your CMS UI, at the /admin page, you should see a list of your collections, so far we've only added **Blog** so that's all there will be for now.
- If you start creating a new blog, you'll have to fill in all these field are required by default so you will have to fill them in for now (we will revisit that later)
- You can publish this post and it will now be available for a page to display on your site.

### So where is the blog/post we just wrote stored?

If you check your repo on github.com (or fetch changes into your local repo using Github Desktop or Git CLI), you will see there's now a new commit that has been made for you, it's message will be in the format:

> Create Blog “*`my_blog_post_title`*”

where `Blog` is the name of the collection and the `my_blog_post_title` is the slug/filename (in this case it's our title).

This is the magic that git connect does for us, it allows Netlify CMS to commit a file for whenever you add a new post.


### Where's the page?

So we've added a blog post via the CMS but where's the page on our 11ty site.
Well it's worth noting in everything we did above, we haven't added any links to any of these new blog posts in the rest of site like our navigation bar or the home page.

However there's a tool 11ty gives us to make it easier to find all the accessible pages on our site.

Everytime you save any content on your site (whilst using `npm start watch` or when you commit and push and Netlify deploys the site), 11ty generates a list of all the pages on your site and the links you have.

- Navigate to `page-list/` (either on localhost or netlify)
- You should see a list of all the pages accessible on your site
  - Because our collection is called blog, you should see a link something like `blog/example-blog/`

**If you can see your the content you filled in the CMS in the page, that's great!**

You will notice that we're missing the rating and the image that was part of the blog, we'll add that next. After that, we'll make it easier to access this collection's links (the blog pages in this example)


-----

# Section 2 - Displaying the correct content from Netlify CMS and more

So on our blog page `/blog/example-blog/` we can see our title and body but not the image or the rating. That's because previously we created a new layout for our blog `layouts/blog.njk` but we haven't updated it to display any data that wasn't on the posts that came with 11ty. **Let's change that now!**

## Adding the fields from CMS into our blog template page

- Open the `blog/example-blog.md` file in VSCode that the CMS created for us. Mine looks something like this:

```
---
layout: blog
tags: blog
title: Example blog
date: 2021-02-23T20:50:03.743Z
thumbnail: /images/uploads/octocat-1607465711272.png
rating: 5
---

This is a 5 star post
```

### What's going on here?

So the most of the data from the fields in CMS in is the top part of the file, this is the front matter block. This allows us to simply have some data stored alongside our Markdown or HTML to make it easier to do templating. (We'll cover this simply but if you want to read more -  [11ty's docs on Front Matter](https://www.11ty.dev/docs/data-frontmatter/) )

You might notice the `body` field is missing but that's just because it's actually not in the front matter block, but is the rest of the document.

- The `body` in this case is *This is a 5 star post*

### Where's the layout for this then?

So you can see the first field, layout just has the value/string of `blog`, so how does it know which layout template to use?

Eariler we added the `eleventyConfig.addLayoutAlias("blog", "layouts/blog.njk");` to our `.eleventy.js` config file. This basically means when 11ty sees `layout: blog` it will substitute:

- `blog` > `layouts/blog.njk` - so it can actually use the layout for this example blog

**So now we know our layout is in `layouts/blog.njk` we can modify this template to show the data sorted in these fields.**

### Showing data from our fields in our templates

- Open `layouts/blog.njk`, you should see something like this:

```njk
---
layout: layouts/base.njk
templateClass: tmpl-post
---
<h1>{{ title }}</h1>

{{ content | safe }}

<hr>
<ul>
  {%- set nextPost = collections.posts | getNextCollectionItem(page) %}
  {%- if nextPost %}<li>Next: <a href="{{ nextPost.url | url }}">{{ nextPost.data.title }}</a></li>{% endif %}
  {%- set previousPost = collections.posts | getPreviousCollectionItem(page) %}
  {%- if previousPost %}<li>Previous: <a href="{{ previousPost.url | url }}">{{ previousPost.data.title }}</a></li>{% endif %}
</ul>
```

This is just what was copied over from post.

- *(optional)* First, you might want to change `tmpl-post` to something like `tmpl-blog`
  -  What this field does is add `tmpl-post`/`tmpl-blog` as a class to the `<main>` tag for the generated html to allow you to style it more easily
  -  Like so: `<main class="tmpl-post">`
  -  You can check this by inspect your pages and finding `<main` or by looking at the generated HTML if you're running NPM/11ty locally

- We can remove everything from `<hr>` to the `</ul>`, this is just for displaying the next and previous post but this is isn't relevant as this is a blog not a post

#### Adding the rating into the template

-  So just below the `<h1>` you can add the following:

```njk
<p>
  <span style="font-weight: bold;">Rating:</span>
  {{ rating }}
</p>
```

- For the the example blog above the in the front matter we had `rating: 5`, in this case the `{{ rating }}` would be substituted for `"5"`

So that's a simple example, now for a little bit more with templating

#### Adding the image

Looking again at our Front Matter block for example, we can see there's `thumbnail: /images/uploads/octocat-1607465711272.png` so we can use this to display images on these pages.

So we can add the following below our content:

`<img src="{{ thumbnail | url }}"/>`

which results in the following:
`<img src="/images/uploads/octocat-1607465711272.png">`

**So what's the `| url` about?**
This one of 11ty's filters (there are also Nunjucks filters too) which modify the data passed into a templating block. This one here [(from docs)](https://www.11ty.dev/docs/filters/url/):

>  Works with the pathPrefix configuration option to properly normalize absolute paths in your content with the pathPrefix added. Useful if you host your site on GitHub Pages, which normally live in a subdirectory, e.g. <https://11ty.github.io/eleventy-base-blog/>. We set pathPrefix: "/eleventy-base-blog/" and our absolute links all have this prepended to the beginning.

> If you don’t need pathPrefix (or don’t ever plan on moving your site’s top-level directory structure), you probably don’t need to use the url filter.

It also provides some samples of how it transforms the URLs on the doc page.

So whilst it might not be needed, it doesn't harm and it future proofs your templates so that things don't break if your site structure changes in the future.


#### Checking it all works

At this point, either run NPM or commit and push and check your blog pages look the way you expect with the new rating and image!


## Creating a list of all blog posts (collection posts) to our site

At the moment, it's quite difficult to find our blog posts so let's make a page that will add a list of blog posts that will be generated for us.

### Add a page to contain all posts

So we'll add a new page and add a link to it from the navigation bar.

*Note: there are many ways to create a new page, this is just one of them.*

- Create a `blog.njk` file in the top level of your folder (next to `index.njk`).
- Add this front matter section to the top of the file

```yaml
---
layout: layouts/home.njk
permalink: /blog/
eleventyNavigation:
  key: Blog
  order: Latest
title: Blog list
---
```

Let's break down what this is doing:

- `permalink: /blog/` - Means that this page will live at *.com/blog
- `eleventyNavigation` - Will add this to our nav bar
  - `key: Blog` - will give the link in the nav bar the name of blog
  - `order: Latest` - Will put this as the last link
- `title: Blog list` will be used in the HTML as the title of the page

**Make sure you can see a new page in your site from the main navigation**

If you get a blank page (not the 404 - content not found one), you're all good 👍 Let's add some HTML so it's not blank.


### Add HTML onto the page

So first things first, we have a title defined in our data so lets add that here so our `blog.njk` looks like so:

```njk
---
layout: layouts/home.njk
permalink: /blog/
eleventyNavigation:
  key: Blog
  order: Latest
title: Blog list
---

<h1>{{title}}</h1>
```

Now we have a heading on our page but that's not super useful.

### Adding a list of posts onto the page

So we need to look through our posts so we can grab the link and title for them.

11ty has a way of grouping sets of data together (like a list of pages/posts), these are called [Collections (read more about them on the docs)](https://www.11ty.dev/docs/collections/).

An easy way to make these is grouping relevant collections of pages with tags. Previously, we added the `tags` field to our blog posts with the CMS. This ended up adding `tags: blog` to frontmatter section of the blog.

This means that 11ty will automatically group all of the pages with the same values in a collection that can be accessed in template file (`.njk` files) with `{{collections.blog}}`.

If you try and just and refrences this in a template like so: `<h1><{{collections.blog}}/h1>` you'll end up with some not very useful HTML like: `[object Object],[object Object]`.  That's because this is a Javascript object with multiple values so when it tries to convert it into human readable text we don't get much out.

**A more useful way of using collections**

So we can use [Nunjuck's `for` loop](https://mozilla.github.io/nunjucks/templating.html#for) in order to look through in each entry in the list of blogs and grab relevant data.

So if we write something like this:

```njk
{% for blogpost in collections.blog%}
   <a href="{{blogpost.url}}">{{blogpost.url}}</a>
{% endfor %}
```

and it will loop over every page definied that has a tag of `blog` and then generate the HTML with the url for that page.

Let's break this down a bit:

- So we use `{%` `%}` to wrap any logic(code) we use in Nunjucks (so that it's not read as plain text or HTML and isn't just put on the page
- `for blogpost in collections.blog`
  - So this is meant to be a nice way of writing a for loop in a way that is *'human-readable'*
  - `for` is the keyword to say we're going to loop throught a list
    - `blogpost` is just varible name for each *thing*, in the list. We could call this whatever we want, `x`, `foo`, `thingy`. but it's best to make it the name of a singular object in the list of things:
      - `fruit` in `fruits`
        - `blogpost` in `blogs`
        - `article` in `articles` etc.
    - `in` is there as we're saying we want the `singular in list`
    - `collections.blog` is the list we want to look through. `collections` is a special keyword in **11ty** and we're looking at the `blog` list because all the relevant pages for us have that in their `tags` value.
      - Alternatively, if you had a group of pages on your site with the `tags` value of `recipes`, to loop through those you'd have to say `collection.recipes`
- We have to add an `{% endfor %}` after any HTML/code related to look through the list.


**What if we want to get different data from our blog posts?**

So all of the data that was in the front matter block for our blog:

```yaml
---
layout: blog
tags: blog
title: Example blog
date: 2021-02-23T20:50:03.743Z
thumbnail: /images/uploads/octocat-1607465711272.png
rating: 5
---
```

can be refrenced in our loop, in this case to access `title` or `rating`, we'd use
`{{ blogpost.data.title }}` and `{{ blogpost.data.rating }}`.

Everything in the **Front Matter** block is added into `data` so we can refrence it.
You can read more about [**11ty**'s data keyword and how to populate it on the docs](https://www.11ty.dev/docs/data/).

So if we wanted to add that to the HTML on our page we could write something like:

```njk
{% for blogpost in collections.blog%}
<p>
    {{blogpost.data.title}} - <a href="{{blogpost.url}}">{{blogpost.url}}</a> - {{blogpost.data.rating }} ⭐️
</p>
{%endfor%}
```

That would generate:

```html
<p>
    Example blog  - <a href="blog/example-blog/">/blog/example-blog/</a> - 5 ⭐️
</p>
```


--- Old note 
*Optional*

- find the `eleventyConfig.addLayoutAlias("post", "layouts/post.njk");` line that should already be there
  - Copy that line and paste it below, rename the it so the layout alias is blog and so is the layout name, like so:
    - `    eleventyConfig.addLayoutAlias("blog", "layouts/blog.njk");`
    - We'll need to also create this new layout, for now, make a copy of `layouts/post.njk` and rename to `blog.njk`

*Right that's the weird bits out of the way, now we'll be going through the same as docs but summarised and simplified (and specific to 11ty)*
