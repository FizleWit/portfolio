# Portfolio
My personal portfolio website, hosted at [dopeamine.tech](https://dopeamine.tech) using GitHub Pages.

## Purpose
I wanted an easy-to-maintain landing page for my self-hosted applications that would always be available.

In addition to serving as a landing page, it gives me a place to share my thoughts, publish projects, and showcase things like my .dot files and useful Bash scripts.

## Getting Started

####  Prerequisites
This project uses Git submodules for some of its dependencies, including the Blowfish theme. Make sure you have Git and Docker Compose installed before getting started.

#### Clone the Repository
Clone the repository and initialize its submodules:

```
git clone --recurse-submodules git@github.com:FizleWit/portfolio.git
cd cd portfolio
```
If you've already cloned the repository without initializing its submodules, run:
```
git submodule update --init --recursive
```

#### Setup the Theme 
Navigate to the Blowfish theme directory and check out the version currently used by this project:

```
cd themes/blowfish
git fetch
git checkout v3.13.0
```

Verify the submodule has been correctly initialized with 
```
git submodule status
```

At the moment the current versions are important:
Hugo: 0.172.3 **see docker file**
blowfish: v3.13.0 **git submodule**
**NOTE TO SELF** update the `github/workflows/hugo.yaml` if updating hugo version 


#### Start the development Environment

once everything prior has been setup start the development environment using Docker compose:
```
docker compose build && docker compose up
```


## Notes

The site was built with Hugo static site generator: [gohugo.io](https://gohugo.io/)

Then themed with Blowfish: [blowfish.pages](https://blowfish.page)


## Design Inspiration

A couple of websites whose designs inspired my site

https://pmnxis.github.io/
https://blastomussa.dev/