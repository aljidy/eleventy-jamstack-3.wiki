# Add Netlify CMS to your 11ty site

The docs will tell you to do almost everything - [Docs link](https://www.netlifycms.org/docs/add-to-your-site/) but there's a couple bits that are left out. 

## Couple of 11ty Gotchas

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

 Taken from this [section in the docs](https://www.netlifycms.org/docs/add-to-your-site/#app-file-structure), it should contain:

