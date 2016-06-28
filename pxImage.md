# pxImage

## Usage

    pxImage(config)

The **config** parameter corresponds to parameters specified in [pxscene2d](http://johnrobinsn.github.io/pxScene2d/docs/)

### Adding effects

    pxImage(config)
        .addEffects(pxImageEffects)

## Example

    pxImage({url:photoUrl,parent:root,x:50,y:50,sx:0.10,sy:0.10})

    pxImageRenderer.render(pxImage({url:photoUrl,parent:root,x:50,y:50,sx:0.10,sy:0.10})
                .addEffects(pxImageEffects()
                  .polaroid(shadowUrl)
                  .topShadow(bgDropShadowUrl)
                  .dropShadow(shadowUrl)
                ))
          
## Anatomy of a pxImage
  
A pxImage is a composition of one or more images within a container. In the image below an image may have effects added to it. These effects are usually in the form of pre/post images that are rendered over or below the image

![](https://raw.githubusercontent.com/diatrophy/pxComponents/master/docs/images/imageAnatomy.png)