# Sprint 6 summary

## Team review

### Yann

For this sprint we originally split the Latex development work between Romain and I but after some time we realised that what we had done could be done in a cleaner way and that we didn't have enough tasks for the sprint. We then both decided that Romain would make the Video feature and I would do the Latex feature. In the end we both had enough tasks and managed to complete them. Otherwise, we still have problems with the tests randomly failing on the CI which takes us a large amount of time to fix.

### Anouk

Since I have been working full time for Balélec for about 10 days (+ 2 days to catch up on my semester project), I was unavailable during most of this sprint. I consequently had 13h of code to do in 2 days. Since my job was to modify old tests to make them pass the CI, I could not accelerate this process much. I had to wait for the CI feedback everytime (some tests passed locally but surprisingly not on the CI). In the end, I managed to do those 13h, but once again late merges invalidated some tests so parts of my work ended up being obsolete. On this occasion some other problems regarding the tests have arisen too, which I have not been able to find a fix to given the limited amount of time. I feel frustrated on several level.

### Romain

At the beginning of this sprint, I had planned to collaborate with Yann on the LaTeX part. We researched a LaTeX library together, divided the work, and started working on it. However, at some point, Yann found another way to code the LaTeX part that was significantly easier and better. That's why, we decided to adopt this new approach and had to delete my initial PR, as it became useless, as all the other tasks I had planned. That's why I began working on adding the video feature to our app.

I also encountered another issue while testing the videos. Since we are using a free version of Firebase, the uploading bandwidth is limited, and I reached the maximum limit. This situation caused a delay as I had to wait until the next day to have access to new free bandwidth. To address this, I reduced the quality of the videos to conserve bandwidth.

### Caroline

For this sprint, first of all, I fixed a problem regarding adding a question with an image. Then I also fixed the way the image was diplayed in question details because it was not practical at all. The image was initially in the title of the question so it was hiding the different answers of the question.
The main task of this sprint for me was to do the voice record, which we did with Luna. My part was to be able to save the record on a file and be able to play it afterward. 
 

### Luna

In this sprint, we worked together with Caroline to implement the voice message feature. I think we worked well together. We however could not manage to add tests because of the same issue we had with the camera, the sensors do not work!

## Scrum Master Review

Overall a really good work has been done. We now have all the feature that we were asked to do: voice record, videos, latex. We still need to improve the coverage because it is a bit below than 80%. Speaking of the coverage, we encounter a lot of issues with the tests that are not working for weird reasons and we would like to have more informations for this type of problem because it is taking us a lot of time when facing these failures.
