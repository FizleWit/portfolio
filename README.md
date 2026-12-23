# Portfolio
Github IO portfolio website hosted at [dopeamine.tech](https://dopeamine.tech)

<<<<<<< Updated upstream
## Purpose
I wanted a easy to maintain landing page for my self hosted application that would *always be up. 

In addition it also gives me a place to post my thoughts, and post things like my .dot files, some bash scripts I use. 
=======
## pin submodule for blowfish or update hugo version in dockerfile

# start server

First time must include templates submodules for blowfish theme
` git submodule update --init --recursive` 
>>>>>>> Stashed changes

## Start Developing

Some of the submodules this site use need to be installed if you want to use the container. Run the following command to install them. 

```
cd themes/blowfish 
git fetch 
git checkout v3.13.0 (currently what I am using )
```

Then you can start with 
```
docker compose build && docker compose up
```

## Notes

The site was built with Hugo static site generator: [gohugo.io](https://gohugo.io/)

Then themed with Blowfish: [blowfish.pages](https://blowfish.page)
