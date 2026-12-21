# The Final Video: How to Record and Upload It

**Due: Tuesday 22 December 2026, 11:30** (before the lecture).

The final video is your project presentation and your defence. The video must be at most 5 minutes long. You must
record the video in one take, without cuts. The video is recorded in English.

The video shows your testing tool and its target as they are on `main` when you record.

You will record the video with Zoom. Zoom records to your computer, also with a free account. Your computer's screen
(your terminal and your editor) and your face appear side by side in the same recording.

![Example layout: your shared screen on the left, your camera with the course background on the right](example_layout.png)

## A. Set-up (once, about 10 minutes)

1. Install the Zoom app on your computer and sign in with a free Zoom account.
2. On zoom.us, open Settings → Recording and turn on these three settings: **Local recording**, **Record video
   during screen sharing** and **Place video next to the shared screen in the recording**. The third setting is
   required: without it, your face and the course background are too small to read.
3. On your computer, give Zoom access to the camera and the microphone. On a Mac, you must also give Zoom the
   **Screen Recording** permission.
4. **Set the course background in Zoom on your computer. A video without this background will not be accepted.**
   Open `final_video/zoom_background.pptx` (see `final_video/zoom_background.png`) in PowerPoint, Keynote or Google
   Slides. Change only the four white texts: `FirstName` (your first name), `LASTNAME` (your last name in capital
   letters), `ToolName` (the name of your testing tool) and `Target` (the name of the system that your tool tests).
   If a name is long, make its text smaller; it must stay inside its card. Then save the slide as a PNG image
   (PowerPoint on a Mac: File → Export → PNG; on Windows: File → Save As → PNG → Just This One; Google Slides:
   File → Download → PNG; Keynote: File → Export To → Images). You may instead change
   `final_video/zoom_background.png` with an AI tool, but check every letter. In Zoom, open **Settings → Background &
   Effects → Virtual Backgrounds**, click **+ → Add Image** and choose your image. Sit between the two dashed lines.
   Your computer's camera must stay on during the whole recording.
5. Make the text in your terminal and your editor large (at least 18 pt), so that it can be read in the recording.
   Close every window that you do not need. Turn on "Do Not Disturb" on your computer.
6. **Before the real recording, take a 20-second trial recording and watch it.** If your voice, your screen, your
   face or the background is missing, the names on the background cannot be read, or the text of the background is
   reversed, fix the settings. You do not upload this recording.
7. **Prepare the thumbnail of your video.** Open `final_video/thumbnail_template.pptx` (see
   `final_video/thumbnail_template.png`) in PowerPoint, Keynote or Google Slides. Change only the texts in brackets:
   the name of your tool, the name of your target, your first and last name, your department and one or two
   contacts (e-mail, LinkedIn or YouTube name; delete the second if you do not need it). Do not write your student
   number. Replace the grey box inside the frame with a real screenshot of your tool's output in your terminal; a
   drawn or AI-made picture is not accepted. Save the slide as a PNG image (1280 × 720).

## B. Recording (step by step)

1. Record in a quiet room. The light must be in front of you, not behind you.
2. On your computer, start the meeting with **New Meeting**. Your camera and your microphone must be on.
3. Open a terminal in the folder of your repository. Click **Share Screen** and share your whole screen. In the
   recording, your screen will be large, and your face with the course background will be next to it. Your name on
   the background must be readable. See `final_video/example_layout.png`.
4. Click **Record → Record on this Computer**.
5. Look at the camera and say the opening sentences:
   > "My name is ‹First Last›. I am a ‹Software / Computer› Engineering student at Istanbul Atlas University.
   > ‹ToolName› is the testing tool that I designed and developed myself in the Software Testing and Quality
   > Assurance course. It tests ‹Target›."

   Then read the **declaration** to the camera, word for word:
   > "I developed this project as the project of the Software Testing and Quality Assurance course taught by
   > Prof. Dr. Vedat COŞKUN. I used AI tools within the law and within the rules that the instructor set for the
   > course. I did not get help from any real person, except the help that the course rules allow. The idea of the
   > project is mine. Only I developed the project, with the AI tools that I used myself."

   Then say in one or two sentences what your tool does. Do not say your student number.
6. On your screen, show these in order, and say in one sentence what you do at each step. Show them one by one,
   not mixed: each of them becomes a chapter of your video (C.3).
   1. In the terminal, run `date` and say your name. Run `git log -1 --format="%h %cd"` and say your commit. This
      must be the commit on `main` that you present.
   2. The target (the system under test) and the test basis (the document, requirement or specification that your
      tests are derived from). Say which test technique you used, for example equivalence partitioning, boundary
      value analysis or decision tables.
   3. Your tool run with one command. Show the output and say the numbers: how many tests ran, passed and failed.
   4. One defect that your tool found (planted or real): what was wrong in the target, the expected and the actual
      result, and how your tool showed it.
   5. How you know that your tests are right: your planted defects (how many your tool found, out of how many), and
      how you measure coverage.
   6. One false alarm of your tool (a failure that was not a defect in the target), or one kind of defect that your
      tool cannot find, and why.
   7. One output of an AI tool that was wrong, how you noticed it, and how you fixed it.
7. Say the closing sentence:
   > "I presented ‹ToolName›, the testing tool that I designed and developed myself in the Software Testing and
   > Quality Assurance course. Thank you."
8. Click **Stop Share**, then **Stop Recording**, then **End Meeting**.
9. Zoom will convert the recording to an .mp4 file. Wait until it finishes. The file will be saved in the
   Documents/Zoom folder.
10. Watch the whole video. Check that your face and the course background are visible next to your screen, that
    the text on the screen can be read, and that your voice can be heard.

## C. Upload

1. Upload the video to YouTube. Set the visibility to **Unlisted** and choose "No, it's not made for kids".
2. Write the title as `TESTING – ‹ToolName›`. Your student number must not be in the title.
   Then upload your thumbnail PNG (A.7) under **Thumbnail → Upload file**. YouTube allows a custom thumbnail only
   after you verify your account with your phone number: open youtube.com/verify once and follow the steps.
   Then add the **chapters** to the description (C.3).
3. **Chapters.** Your video must have the chapters below, in this order, with exactly these titles. Watch your video
   and write the second where each chapter starts. The description starts with the declaration (B.5), written
   word for word. Leave one empty line and then paste the chapter lines. The first chapter line must be
   `00:00`, the times must go up, and each chapter must be at least 10 seconds long.

   | Chapter title (write it exactly) | What must be in this chapter |
   |---|---|
   | `Opening and declaration` | Your screen is shared from the first frame and your face and the course background are readable next to it. You say the opening sentences, read the declaration and say what your tool does in one or two sentences. |
   | `Date and commit` | You run `date` and say your name, then run `git log -1 --format="%h %cd"` and say your commit. |
   | `Target and test basis` | You show the target and the test basis and say which test technique you used. |
   | `Running the tool` | You run your tool with one command and say how many tests ran, passed and failed. |
   | `A defect that my tool found` | You show one defect: what was wrong in the target, the expected and the actual result, and how your tool showed it. |
   | `How I checked my tests` | You show your planted defects (found out of how many) and how you measure coverage. |
   | `A false alarm or a limitation` | You show one false alarm of your tool, or one kind of defect that it cannot find, and say why. |
   | `AI use` | You show one wrong output of an AI tool, how you noticed it and how you fixed it. |
   | `Closing` | You say the closing sentence. |

   Example:
   ```
   00:00 Opening and declaration
   00:45 Date and commit
   00:55 Target and test basis
   01:25 Running the tool
   02:05 A defect that my tool found
   02:55 How I checked my tests
   03:35 A false alarm or a limitation
   04:05 AI use
   04:35 Closing
   ```
   Check on the watch page that the chapters appear on the progress bar.
4. Open the link in a private (incognito) browser window and check that the video plays.
5. Copy `final_video/video.json` to `report/demos/video.json` in your repository and write the link in its
   `final_url` field.
6. Save your thumbnail PNG as `report/demos/thumbnail.png`.
7. You must commit and push from the terminal of your own computer, to `main`, by **Tuesday 22 December, 11:30**.

## D. Be careful

- A video without sound will not be counted. You may wear headphones.
- For privacy, no password, token, API key or `.env` file may appear on the screen, and no other person's e-mail
  address.
- Notifications must be off.
- Show only your own work. Everything you show must be in your repository on `main`.
- The video must be recorded in English.

---


© 2026 Prof. Dr. Vedat COŞKUN. All rights reserved. This document is course material of Software Testing and Quality
Assurance (Istanbul Atlas University, Fall 2026), given to the enrolled students for use in the course only. It may
not be copied, shared or published without written permission. You may give it to your AI assistant for your work in
this course. This notice covers this document, not the work that you make.
