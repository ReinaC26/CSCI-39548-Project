# SerendiQuest 
*This project was developed collaboratively by a team of four; responsibilities spanned frontend development, backend APIs, authentication, and deployment.*    

An AI-powered location-based adventure web app that serves to create personalized, location-based adventures with prompts to encourage users to explore their surroundings in creative and unexpected ways. We integrate Gemini AI for our quest-generating feature through API calls. Users are able to customize their adventure preferences, such as distance, duration, start and end locations, or generate a completely random quest. 

---

## Live Demo: 
https://serendiquest.onrender.com/

---

## Features
### Quest Generator
**Generation Mode Options**:
- Customize Mode: Fine-tune your adventure by setting specific distance, duration, start/end locations, and custom descriptions.
- Random Mode: Let fate decide with a single click to generate a completely spontaneous quest.
- Gemini AI Integration: Leverages Google's Gemini AI to dynamically generate unique quest narratives and objectives based on user input.

**Interactive Quest Display**:
- AI Results: View detailed quest descriptions tailored to your selected mode.
- Google Maps Integration: Visualize your journey with a dedicated map section showing start points, end points, and the calculated route.
- Dynamic Controls: Quickly Regenerate (Random Mode) for a new challenge or Edit Quest (Customize Mode) to tweak your parameters.

### Quest Completion & Tracking
- Feedback System: Once a quest is finished, users can log their experience via a comprehensive completion form.
- Progress Logging: Save your journey with star ratings, short written reflections, and the option to upload a photo to capture the moment of your journey.

### User Profile & History
- Quest Archive: A detailed list of all past adventures, including the original map route, completion date, and quest details.
- Search & Filter: Easily locate specific memories by filtering quests by date or "Favorites."
- Social Sharing: Export and share your completed quests with friends or the community.
- Personalization: Manage your identity with a customizable bio, profile picture, and account settings.

### Social Features
- Friend System: Connect with other adventurers. Find friends using a dedicated search bar and manage your growing friend list.

---

## Tech Stacks
- **Frontend**: React, Tailwind CSS & Standard CSS
- **Backend**: Node.js, Express
- **APIs**: Google Maps API, Gemini API
- **Database**: MongoDB

---

## Setup
1. Navigate to the directory where you want to clone/run/save the application:
    ```sh
    cd example_directory
    ```
2. Clone the repository:
    ```sh
    git clone https://github.com/ReinaC26/csci-39548-project.git
    ```
3. Navigate to the project directory:
    ```sh
    cd csci-39548-project
    ```
4. Then, download the dependencies in package.json:
    ```sh
    npm install
    ```
5. Start the application:
    ```sh
    npm start
    ```
6. In another terminal, run the backend
    ```sh 
    cd backend
    npm install   
    node server.js
    ```
