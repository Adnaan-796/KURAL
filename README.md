# Kural (குரல்) – speak, and your petition is ready

Kural is a voice-first petition writer for civic services. A person speaks their problem in their own language, and Kural turns it into a formal petition addressed to the right government office, ready to save as a PDF.

Built for the Wispr Flow voice-first hackathon, Round 2. Theme: Public infrastructure and civic services. Team: Tech fusion.

## The problem

When a street has no water for days, a pension stops, or a ration card is stuck, the first step is a written petition. Many people in towns and villages cannot write formal Tamil or English, so they queue outside the taluk office to pay a petition writer or ask a relative. Kural lets them do it by speaking, in the language they already use every day.

## Run it with Docker

1. Start Docker Desktop.
2. In this folder, run:

```
docker compose up
```

3. Open http://localhost:8080 in Microsoft Edge or Chrome and allow the microphone.
4. Stop with Ctrl+C.

The compose file starts an nginx container that serves the app on port 8080. No extra steps and no API keys are needed.

## Live link

https://adnaan-796.github.io/KURAL/

## Environment variables and API keys

None are required. The app starts and runs without any key and writes the petition from its built-in template.

For more formal wording, a free Gemini API key can be pasted into the AI key box at the bottom of the page. The key is stored only in the browser and is never part of this repository. With a key, the problem text, name and locality are sent to the Google Gemini API to write the petition body.

## How it works

1. Choose the petition language and the state. Tamil and Tamil Nadu are selected by default, and the state is added to the address in the letter.
2. Tap Start and say the problem and for how many days.
3. Kural repeats the problem back, and the person says yes or no.
4. Kural asks the name and locality by voice and confirms each answer by voice.
5. The optional mobile number is entered on an on-screen keypad and needs 10 digits.
6. Kural picks the department from keywords in the problem: water, ration card, pension, electricity or road. Otherwise it addresses a general department.
7. Kural writes the petition with sender, date, recipient, subject, body and closing. The person saves it as a PDF with the browser print dialog.

Every question is shown as text and spoken aloud, and every answer can also be typed. Number words followed by a day, week, month or year are written as digits, so "two days" becomes "2 days". Names and places are capitalised.

## Languages

Tamil, Hindi and English. Each language has its own spoken questions, yes and no words, department keywords and petition format.

## Requirements

- Microsoft Edge or Chrome with microphone permission and an internet connection, for browser speech recognition.
- A voice for the chosen language installed on the device, for spoken questions.
- Docker Desktop, to run with `docker compose up`.

## Dependencies

- Browser speech recognition and speech synthesis in Edge and Chrome
- Google Gemini API, optional, for formal wording
- Docker and nginx to serve the page
- GitHub Pages for the live link

## Repository

- `index.html` is the whole app.
- `docker-compose.yml` starts the app with `docker compose up`.
- `README.md` is this file.

## Next steps

More Indian languages and states, WhatsApp sharing, department icons and offline use.
