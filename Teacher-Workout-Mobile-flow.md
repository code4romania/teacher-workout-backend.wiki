The UI for the mobile application is [in the Figma document](https://www.figma.com/file/uLiqrlxmOB5xCppIzmiUXV/Teacher-Workout?node-id=0%3A1). 

In order to export an image from the Figma document, make sure you have the **Move** selection mode active, click on that image, the select Export in the right-hand side of the screen. Click the **+ icon** and export the assert. [Here's a screenshot of the process](https://drive.google.com/file/d/1KJncuAGFvKEo6zrjC9H3O59auITE0q2h/view).

# Account Creation
[This is the Figma flow for the account creation](https://drive.google.com/file/d/1j0gdLKHi2zVbPNJqvGmQCdKkjGhaQtkU/view?usp=sharing_). Open the [Figma doc](https://www.figma.com/file/uLiqrlxmOB5xCppIzmiUXV/Teacher-Workout?node-id=0%3A1) in order to follow along. 

A user can create an account using:
* their e-mail address and password - an e-mail is sent to their address in order to confirm their account
* Google OAuth 2.0 flow
* Facebook OAuth
* Apple ID

If a user is not logged in and opens Teacher Workout, the first screen they see is [this one](https://drive.google.com/file/d/12NcJA1TtyGyaB3h-8toVoYUJGhJa-k6M/view?usp=sharing). 

Once a user logs into Teacher Workout, they are taken to their [Home screen](https://drive.google.com/file/d/1c8ONN6GTeeSGMX9U-wlHfQicNm3T9q6V/view?usp=sharing). 

After a user creates an account and verifies their e-mail address / completes the Google / Facebook account creation flow, they go through several Onboarding screens. All they have to do is click Next. If they quit the app during the Onboarding process, the next time they open the app and log in, they are taken back to the Onboarding process. **They can't access any other part of the app until they have gone through the Onboarding screens.**

After the Onboarding process, a user is taken to the lesson domains listing, in the Figma screen called [First time user - home screen](https://drive.google.com/file/d/1PGH4w2ilLl8RpuEG6wmdWkcOONiKOEiW/view?usp=sharing). After they see this screen once, a successful log in takes them to their [Home screen](https://drive.google.com/file/d/1c8ONN6GTeeSGMX9U-wlHfQicNm3T9q6V/view?usp=sharing). 

# Lesson Flow

[This is the lesson flow section](https://drive.google.com/file/d/1TLjeEvnWmA6HCFjixDJ5BbV6WJ4mkp77/view?usp=sharing). Open the [Figma doc](https://www.figma.com/file/uLiqrlxmOB5xCppIzmiUXV/Teacher-Workout?node-id=0%3A1) in order to follow along. 

Each lesson starts with a screen presenting the Title, subtitle, reading time and two buttons:

* **Începe lecția** takes the user to the next screen
* **Salvează lecția** takes the user to the previous screen. Pressing this button adds the lesson to the **Lecții în curs** section on their [Home screen](https://drive.google.com/file/d/1iYjJb4Co_SP2ytNTEwfdYRMvHgDA-Sij/view?usp=sharing). 

Each lesson consists of text screens with a single button to go forward (and a back button at the top) and quizz screens. Getting the answer right in a quizz highlights the answer and marks it as correct. Getting the answer wrong highlights the answer and marks it as wrong. [These two screens indicate this behavior](https://drive.google.com/file/d/1yT3zHQJ3PWTJ3pdhrEOdCHSv-X_EP8jA/view?usp=sharing). Getting answers wrong does not influence how many points you get at the end.

At the very end, the user gets some Experience Points. Hitting the **Continuă** button takes the user back to the [lesson listing screen](https://drive.google.com/file/d/1phU_HnxV1_W_Yjk8GxfGcY5g9LqTkHM_/view?usp=sharing). There, the lesson they just finished is marked as complete. 

# User Profile Flow
[This is the Figma flow for the user profile](https://drive.google.com/file/d/1AHyMTegyK7OUv2vTTqm4MV-OTCqvSfp-/view?usp=sharing). Open the [Figma doc](https://www.figma.com/file/uLiqrlxmOB5xCppIzmiUXV/Teacher-Workout?node-id=0%3A1) in order to follow along. 

A user can enter their profile by clicking the general purpose **Profil** button in the footer of the app. At the top they can see their avatar along with the total number of Experience Points that they have achieved. 

The **Rezultate** section of their profile lists all the lesson categories, along with the progress the user has achieved in each. The progress is marked as `lessons completed / total number of lessons in the category`.

The **Setări** section of their profile allows them to:

* change their avatar
* change their password
* change the notifications settings
* log out
* delete their account

# General Purpose Flows
[These three general purpose buttons](https://drive.google.com/file/d/1cK1jOi1WKXiuKgr05w9kIbeeQqgHNBG7/view?usp=sharing), which exist in the footer of every screen, lead the user to the following sections:

* the **Descoperă** button takes the user to [First time user - home screen](https://drive.google.com/file/d/1PGH4w2ilLl8RpuEG6wmdWkcOONiKOEiW/view?usp=sharing)
* the **Acasă** button takes the user to the [Home screen](https://drive.google.com/file/d/1iYjJb4Co_SP2ytNTEwfdYRMvHgDA-Sij/view?usp=sharing)
* the **Profil** button takes the user to [their user profile](https://drive.google.com/file/d/1TLjeEvnWmA6HCFjixDJ5BbV6WJ4mkp77/view?usp=sharing)