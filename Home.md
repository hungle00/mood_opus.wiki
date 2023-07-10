## Intro
**What is Mood Opus?**  
It is a media design moodboard where you can upload audio and image files, embeds Youtube and Bilibili,... links and discuss them with others.   
It was inspired by Julian Rubisch https://www.stimulusreflexpatterns.com/ . 

Mood Opus is a useful tool if you want:
- Collect media links based on favorite topics from multiple social media platform link Youtube, Bili, ...
- Create a media moodboard for your current mood and sharing with your friends.

## Use case
- User can create a new account ( by email, password ), or oauth with Google, Twitter.
- Users can create their own board, each board can have many embeds. There are 2 types of embed:
  - Embed Link: from YouTube, Bilibili, SoundCloud, ...   
  - File Upload: allow image, audio.
- The board can be private or public. If the board is private, only people who are invited can view this board.
- The user that creates one board is the owner and can invite other members to their board.
  - If the user that is invited doesn't have an account, send an invite email
  - If the user that is invited has an account, send a notification.
- Each member have 2 roles in board:
  - Editor: can add embeds.
  - Viewer: can view, react and comment.
- User can search boards, search embeds in a board, filter embeds by embed link or file upload.
- User can sync file with Google Drive.

## Tech stack
- Ruby 3 + Rails 7
- Hotwire ( turbo + stimulus )
- TailwindCss
- Postgresql
- Redis 
- AWS S3 (for storing images, and audio file upload )
- Deployment: choose later based on a lower price

## Database diagram
![db diagram draff](https://user-images.githubusercontent.com/39127302/248523966-6c6d056f-ab71-4789-8d45-03446428443b.png)
This diagram is just a draft diagram, I borrow it from Julian Rubisch.   
The real app can have some more features like notifications, reactions, and rich text, so can have more models.
