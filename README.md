# Madhuraa — A Little Universe (Romantic Twilight Edition)

A six-chapter interactive Tanglish website with individually locked chapters, playful wrong-answer feedback, a headphone welcome gate, background music, and a final name + birthday challenge.

## Run in VS Code
1. Extract the ZIP.
2. Open this folder in Visual Studio Code.
3. Add your licensed/owned MP3 to `assets/` and name it `background.mp3`.
4. Install the **Live Server** extension.
5. Right-click `index.html` → **Open with Live Server**.

## Before sharing: set your birthday
Open `index.html` and find:

```js
const PERSONAL = {
  name: "Kesava Perumal",
  dob: "DD-MM-YYYY"
};
```

Replace `DD-MM-YYYY` with your actual date of birth in that exact format. You can change the name to the exact full name you want her to enter.

## Music and headphones
The first screen asks Madhuraa to wear headphones. Music begins when she presses **I'm ready — Enter**. This click is required because browsers generally block autoplay before user interaction. Add your MP3 at `assets/background.mp3`.

## Personalise
The six question/message objects are in the `chapters` array in `index.html`. Edit the questions, options or Tanglish wording to match your real conversations.

The final page ends with the playful line: **“Finally… marakka maatala enna? 😂”**

This is a fun gift, not secure authentication: quiz answers are visible in the source code.


## Final multiple-choice challenge
After all six chapters are unlocked, the bonus round appears in the chapter lobby. It asks for your full name and birthday as two separate multiple-choice questions. Edit `PERSONAL.name` and `PERSONAL.dob` in `index.html`; birthday distractor options are generated automatically from your actual date. Edit `NAME_CHOICES` to change the name options. A correct pair opens a larger funny celebration followed by a cheerful goodbye.
