[MoveNet on Scratch](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/main/movenet-on-scratch.js) will always be subject to updates.

# Introduction
[MNoS](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/main/movenet-on-scratch.js) is a Scratch extension that allows users to use [MoveNet](https://www.tensorflow.org/hub/tutorials/movenet), an extremely fast AI that detects 17 keypoints in a human body. **Note that this isn't generative AI** — so it serves as a tool rather than a potential replacement of human art and ingenuinity — and it runs on your own device — so **it doesn't require gigantic data centers**.

Note that everything in this extension might be a bit rough around the edges. I'm 14 as of writing this and I don't know as much Javascript as I should to make [MNoS](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/main/movenet-on-scratch.js). Even still, I believe it may help SOME people... welp, it's helping me at least! ^^

Let's get to what matters now!

# Blocks
## Get output from wecam
This block sends whatever is on the webcam to MoveNet. **Running this block for the first time causes a lot of lag, so make sure to run it in a loading screen or something like that!** After the first time, though, it works flawlessly and without any lag on moderately modern devices.

![](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/0d9941ece6601bd5b02fc93fabbaa67e92dd1a48/wiki_imgs/movenet_outputFromCam.png)
## Get [data] of [limb]
This block outputs either the x, y or confidence value for a specific part of the body. Note that the X and Y values will return small decimal numbers from 0 to 1, so you'll need to do some simple math to accurately display the coordinates on the stage. The confidence value represents how confident the AI is about if it got the limb right or not.

Note that if the confidence value for the chosen limb is below the minimum confidence allowed, the value isn't shown. To set the minimum confidence to a desired value, use the "set minimum confidence to" block.

![](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/2a5feeadeaa0c3cd44de1a974bd90076ceb53479/wiki_imgs/movenet_datOfLimb.png)
## Set minimum confidence to (value)
Set a value between 0 and 1.

![](https://github.com/fkpcomposer/FKPC_jankyUtils/blob/6a40e9766a383c6ad74edea45ec596bbd1f3c5be/wiki_imgs/movenet_minimumConfidence.png)