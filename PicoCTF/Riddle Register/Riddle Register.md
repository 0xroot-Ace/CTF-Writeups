# Riddle Registry

## My thought process and execution

Initially, the file appeared to be a single-page PDF. It's got black mask obscuring some content. My first thought was to _demask_ the blacks, but I didn't quite know any methods at the time, so second thought was to extract more metadata from the file using command-line tools. I recalled that metadata was a key aspect mentioned in the challenge.

![Initial PDF](1.png)


![Black Mask Observation](2.png)

I then used tools like `stat`, `exiftool` to examine the file's metadata. The author tag immediately caught my attention. The string within this tag resembled a Base64 encoded value due to the trailing '=' character. I copied this string and decoded it using `base64 -d`.

![Exiftool Output](4.png)

![Author Tags Highlighted](6.png)

![Base64 Decoding](7.png)

![Video Walkthrough](8.mp4)

#FLAG CAPTURED! 