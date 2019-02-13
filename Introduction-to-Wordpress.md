## Wordpress basics

### What is Wordpress?

Wordpress is a CMS (content management system) used to generate webpages accessible on the internet. It started it's life as a basic blogging platform and quickly grew into one of the most popular CMS's around. Other CMS's include Drupal, Joomla, Symphony CMS, mySource Matrix and plenty more.

### Why use a CMS?
Static websites are great when you have a limited number of pages and you are maintaining the site yourself - they aren't so good if you have a lot of pages with different content and need to allow others to update them. That's where a CMS comes in. A good CMS will allow you to manage user roles (admin, editor, subscriber etc), as well as allow the user to update page content through a nice graphical user interface. 

### How do they work?
Unlike a static website, a CMS needs to be run on a server as the pages are generated automatically according to database requests - this is all hidden by the CMS. The basic process is: When you click on a page name, it goes to the database, looks for that page data, finds the content, inserts it into a template and returns a generated HTML page to the user - all done in under a few seconds. 

> **I'm still not convinced why I would use a CMS!**

> Picture this: you've got an image gallery with 20 photos, you need to get them online quickly and show both the thumbnail and a larger image within a modal style box when it is clicked on. You could manually resize each image in photoshop, before hard coding the HTML required to show each individual image - or you could just upload them to to your CMS and allow it to resize and generate the code to show them. 

### What is a template?
The templates are one of the key components of a CMS. They are the individual files that generate the appearance of your site - these are predefined by the Wordpress system. 

A group of template files is known as a **theme**, which includes all the various templates and relevant files used to modify the appearance of your website. 

### The theme
The theme is where you will focus your efforts. The beauty of Wordpress is that you can quickly and easily create different themes that will quickly change the whole appearance of your site - without having to update every single page. 

A theme consists of a number of different templates, the CSS, a functions file and any other relevant theme related data (e.g. images for the logo, favicon etc).

>**But I know nothing about creating a theme!**

>Yes you do! 

The wordpress theme files are written in PHP - another programming language - however, the PHP code is merely inserted into an exisiting HTML document. So when it come to writing (or editing) a Wordpress theme you really just need to have e good knowledge of HTML and CSS (which you all do). 

Go have a look at a demo Wordpress site I've installed [here](http://dev.beneb.com/testwp/), open up the inspector and have a look at the code. What do you see?

	<main id="main" class="large-8 medium-8 columns" role="main">

		<!-- To see additional archive styles, visit the /parts directory -->
		<article id="post-9" class="post-9 post type-post status-publish format-standard hentry category-uncategorized" role="article">					
			<header class="article-header">
				<h2><a href="http://dev.beneb.com/testwp/?p=9" rel="bookmark" title="My new post">My new post</a></h2>
				<p class="byline">
				Posted on September 8, 2016 by <a href="http://dev.beneb.com/testwp/?author=1" title="Posts by beneb" rel="author">beneb</a>  - <a href="http://dev.beneb.com/testwp/?cat=1" rel="category">Uncategorized</a></p>		
			</header> <!-- end article header -->

			<section class="entry-content" itemprop="articleBody">
				<a href="http://dev.beneb.com/testwp/?p=9"></a>
				<p>My new post!</p>
			</section> <!-- end article section -->

			<footer class="article-footer">
				<p class="tags"></p>
			</footer> <!-- end article footer -->				    						
		</article> 
	</main>

That's right, plain ole-HTML. So how do I edit it? Well you don't really need to. To change the appearance, all you need to do is edit/ write some CSS.