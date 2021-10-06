The lab website is built with the [`academic` theme](https://themes.gohugo.io/academic/) of HUGO. It can be edited either through the admin page or via github.

# Editing the website (common tasks)
## Cloning the website to edit
`git clone git@github.com:neurogenomics/neurogenomics-lab-website.git`

## Creating your profile on the lab website

Please create a profile for yourself on the lab website. The website is managed through github. An individuals profile is created through pushing a config page into a person's folder, e.g. [Roxy's folder](https://github.com/NathanSkene/NathanSkeneNetlift.github.io/tree/master/content/author/roxy). No matter how long you'll be in the lab would be great if you could create a profile. Easiest way is to send me a profile photo, with a short bit of descriptive text, details on your degrees and links to github/twitter/linkedin pages.

## Change the categories of people (e.g. add bioinformatics)
Edit in this doc: `https://github.com/NathanSkene/neurogenomics-lab-website/edit/master/content/home/people.md`

## Change the text or background image in 'whats new'

Edit `/content/home/slider.md`

## Importing publications from bibtex

Use the academic-tool: `https://github.com/wowchemy/hugo-academic-cli`

Goto Orcid and export to bibtex: `https://orcid.org/my-orcid`

Copy works.bib into the root folder

Run this command in terminal from root dir: `academic import --bibtex works.bib`

## Adding a news post

Create a new file/folder equivilent to:
`neurogenomics-lab-website/content/post/welcome-di-hu-to-the-lab/index.md`

Or just use the [content management system](www.neurogenomics.co.uk/admin)

## Edit the homepage text
Edit the contents of `/neurogenomics-lab-website/content/authors/admin`

# Editing major structural elements
## Add new types of sections / widgets
The widgets/sections that are available are described [here](https://wowchemy.com/docs/page-builder/).

In short, go here: `https://github.com/NathanSkene/neurogenomics-lab-website/tree/master/content/home` and toggle `active=true` and vica versa 

## Managing the site / DNS

For instance, if you want to control who can login to the content management system then go to `https://app.netlify.com/teams/nathanskene/sites`

## Invite / remove users who can access the content management system

I did have Github authentification setup until 6th Oct 2021... But there doesn't seem to be any way to restrict the users which can login with that. Instead I switched to inviting users. This is managed via https://app.netlify.com/sites/modest-wing-c6e306/identity
