The lab website is built with the [`research group` theme](https://github.com/wowchemy/starter-hugo-research-group) of HUGO. It can be edited either through the admin page or via github.

# Editing the website (common tasks)

You can either clone the git repository to your own local machine or make changes to the git project on GitHub. If you choose to clone the git repository on your own machine, here's how to do it: 

1. Open terminal and clone the website to edit with the following command:

`git clone git@github.com:neurogenomics/neurogenomics-lab-website.git`

2. Set working directory to this project directory with cd and edit/add files as necessary. 

3. Push the changes you have made with the following commands:

`git add . --all`
`git commit -m "Write your commit message here (e.g. Added new profile for <new lab member>".`
`git push`

4. Your edits have now been pushed to the website and in a couple of minutes, you can see the changes on the website.

## Creating and editing your profile on the lab website

Please create a profile for yourself on the lab website. The website is managed through github. An individuals profile is created through pushing a config page into a person's folder, e.g. [Roxy's folder](https://github.com/NathanSkene/NathanSkeneNetlift.github.io/tree/master/content/author/roxy). No matter how long you'll be in the lab would be great if you could create a profile. Easiest way is to send me a profile photo, with a short bit of descriptive text, details on your degrees and links to github/twitter/linkedin pages. 

If you want to add your own profile yourself on GitHub, there's also a profile template in `content/home/profile_template.md`. You can copy this, rename it to `_index.md` and create a personal folder (name not including spaces) under `content/authors/`. Add a profile picture in this folder as well and name it as `avatar.jpg` or change the `avatar_filename` variable in the newly created `_index.md` file to the file name of your profile picture. If there's social links you want to delete, simply remove these lines (e.g. twitter) if you don't want them to be included in your profile. You can make further edits to your profile by editing the `_index.md` file, e.g. if you want to update your bio or change your profile picture.

*NOTE*: The user_groups variable has to be set to the correct group the lab member belongs to. These groups are listed under "user_groups" in https://github.com/neurogenomics/neurogenomics-lab-website/edit/master/content/home/people.md (e.g. Alumni).

## Change the categories of people (e.g. add bioinformatics)
Edit in this doc: https://github.com/neurogenomics/neurogenomics-lab-website/edit/master/content/home/people.md

## Change the text or background image in 'whats new'/top section of the web page. 

Edit `/content/home/welcome.md`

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
