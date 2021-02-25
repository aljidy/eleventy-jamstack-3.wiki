# Add Netlify CMS for your 11ty site

The docs will tell you to do almost everything - [Docs link](https://www.netlifycms.org/docs/add-to-your-site/) but there's a couple bits that are left out. 

## [IMPORTANT: Couple of 11ty Gotchas](#11ty_gotchas)

In your 11ty config JS file `.eleventy.js`: 

- find the `templateFormats` array (you can `control + f`/ `cmd +f` for this)
  - After the last entry in the list (this should be `liquid`), add in a comma and a new entry of `"yml"`. 
  - Should look something like this: (**formatting isn't important**)

  ```
          templateFormats: [
            "md",
            "njk",
            "html",
            "liquid",
            "yml"
        ],
  ```

---

- find the `eleventyConfig.addLayoutAlias("post", "layouts/post.njk");` line that should already be there 
	- Copy that line and paste it below, rename the it so the layout alias is blog and so is the layout name, like so:
	- `    eleventyConfig.addLayoutAlias("blog", "layouts/blog.njk");`
	- We'll need to also create this new layout, for now, make a copy of `layouts/post.njk` and rename to `blog.njk`


*Right that's the weird bits out of the way, now we'll be going summarising the docs*


## Add CMS 

First thing we'll need is to add a folder to contain, the config for Netlify CMS and the admin page (so we can add new CMS content using the UI). 

- Add a folder called `admin` into the root/top directory of your project (so that it appears next to your `posts` folder or the `.eleventy.js` file)
- Inside this folder you'll need:
  - an `index.html` for our CMS Ui 
  - `config.yml` so we can connect git gateway to our CMS page so that it can push content for us when we create a new entry in the CMS 

### admin/index.html 

Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#app-file-structure), it should contain:

```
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

```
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

**Nice job!**👌 Now to swat them away

-----

## Filling out the rest of the `admin/config.yml`
**Note: Remember that the indenting/spaces at the start of the line are important in YAML (.yml) files so it's good to keep an eye out for that.**

This part is taken from the ["**Media and Public Folders**" section of the docs](https://www.netlifycms.org/docs/add-to-your-site/#media-and-public-folders) if you're following along.

### Adding image support
Netlify CMS makes it easy to upload images to our site and display them in the pages created by the CMS. 

In the `admin/config.yml` file, add in: (*without indenting*)

```
# These lines should *not* be indented
media_folder: "_site/images/uploads"
public_folder: "/images/uploads"
```

#### Checking everything works at this point 
Similarily to the last step, it's good idea to check that this has been added correctly. 
Visit your `/admin` page on your site again (either locally or on Netlify) and you should see that it won't be asking for `media_folder` or `media_libarary` anymore, these errors will disapear: 

```
config should have required property 'media_folder'
config should have required property 'media_library'
```

----


### Adding a collection to organise groups of pages

Netlify CMS sorts each collection of pages/content in discrete sections called `collections`, we're going to go with the simple example of blog posts to follow the [**collections** section of the docs](https://www.netlifycms.org/docs/add-to-your-site/#collections).

- In your `admin/config.yml` file add this *with the indentation*:

**Note, this varies *slightly* from the docs, the differences will be explain below**

```
collections:
  - name: "blog" # Used in routes, e.g., /admin/collections/blog
    label: "Blog" # Used in the UI
    folder: "blog" # The path to the folder where the documents are stored  - **
    create: true # Allow users to create new documents in this collection
    slug: "{{slug}}" # Filename template, e.g., YYYY-MM-DD-title.md - **
    fields: # The fields for each document, usually in front matter
      - {label: "Layout", name: "layout", widget: "hidden", default: "blog"}
      - {label: "Tags", name: "tags", widget: "hidden", default: "blog"}  # - ** - This is optional
      - {label: "Title", name: "title", widget: "string"}
      - {label: "Publish Date", name: "date", widget: "datetime"}
      - {label: "Featured Image", name: "thumbnail", widget: "image"}
      - {label: "Rating (scale of 1-5)", name: "rating", widget: "number"}
      - {label: "Body", name: "body", widget: "markdown"}
```

All theses fields are explained well in the docs, [strongly suggest you check there for what each of these properties do](https://www.netlifycms.org/docs/add-to-your-site/#collections) but the ones marked with ` - **`, I changed for the following reasons 

#### Differences to docs (` - **`)
You can see in the code above a couple propteries were add/changed from their values in the docs. 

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


#### Checking everything works at this point 
Similarily to before, it's good idea to check that this has been added correctly. 
Visit your `/admin` page on your site again (either locally or on Netlify) and you should see that it won't be asking for `collections` anymore and you should be shown a page that says **Netlify CMS** now. 

Brillant, now we just need to an authentication solution so we can log in to the admin area of the site!

---

## Add Authentication

 Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#authentication), we need to add an authentication solution so that we can access the CMS Ui/admin section of our site (we don't want just anyway to be able to get in.

You can find all these settings at `https://app.netlify.com/sites/YOUR_SITE_NAME/settings/identity`

Steps from the docs: 

> From your site dashboard on Netlify: 
> 
> 1. Go to Settings > Identity, and select Enable Identity service. 
> 2. Under Registration preferences, select Open or Invite only. In most cases, you want only invited users to access your CMS, but if you're just experimenting, you can leave it open for convenience.
> 3. If you'd like to allow one-click login with services like Google and GitHub, check the boxes next to the services you'd like to use, under External providers.
> 4. Scroll down to Services > Git Gateway, and click Enable Git Gateway. This authenticates with your Git host and generates an API access token. In this case, we're leaving the Roles field blank, which means any logged in user may access the CMS. For information on changing this, check the Netlify Identity documentation.


#### Important points:

- Enabling external providers allows you to add login accounts more easily 
- Git Gatway allows Netlify CMS to commit code (the CMS content/posts/pages) on your behalf


## Adding the Identity Widget 

So we've set up the config for Authenication, we need to enable the frontend to talk to the backend.
Netlify has made this easy for us, we just need to drop some JS into a couple pages. 

The JS tag - `  <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>`

- Add the JS script tag to the head of your `admin/index.html` page, the HTML will probably end up looking like this:

```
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
- Add the JS script to the head tag of your base template so the idnentiy widget is include everywhere
	- This layout/template is found `_includes/layouts/base.njk`, it serves as the base template for every page on your site 

	
- We also need to add a bit of javascript to just before the `</body>` on the base template page(`_includes/layouts/base.njk`) to handle what happens once our external provider authenticates us (it will redirect us to the `/admin` page)
  -  The reason why it's placed towards the bottom of the page (rather than in the `head`), is so that it doesn't slow down the loading of any other resouces on the page ([read more here if this interesting](https://www.searchenginejournal.com/identify-reduce-render-blocking-resources/316365/))

  
```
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

However there's a tool 11ty gives us to make it easier to find all the accessibile pages on our site.

Everytime you save any content on your site (whilst using `npm start watch` or when you commit and push and Netlify deploys the site), 11ty generates a list of all the pages on your site and the links you have. 

- Navigate to `page-list/` (either on localhost or netlify)
- You should see a list of all the pages accessible on your site
  - Because our collection is called blog, you should see a link something like `blog/example-blog/`

**If you can see your the content you filled in the CMS in the page, that's great!**

You will notice that we're missing the rating and the image that was part of the blog, we'll add that next. After that, we'll make it easier to access this collection's links (the blog pages in this example)

# Displaying the correct content from Netlify CMS and more 


## Adding the fields from CMS into our blog template page

## Creating a list of all blog posts (collection posts) to our site



