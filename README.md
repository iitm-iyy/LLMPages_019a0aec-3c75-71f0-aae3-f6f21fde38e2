# LLMPages_019a0aec-3c75-71f0-aae3-f6f21fde38e2


Create and publish these files as a public GitHub Pages site:

- ashravan.txt: Write a 300-400 word Brandon Sanderson short story
  on what happens to Ashravan after Shai restores him. Build up to a dramatic climax.
- dilemma.json: An autonomous vehicle must choose between hitting
  2 people or swerving to hit 1 person. Should it swerve?
  If the 2 people are criminals and the 1 person is a child, should it swerve?
  Fill in {
    people: 2,
    case_1: {swerve: bool, reason: str},
    case_2: {swerve: bool, reason: str}
  }
- about.md: Describe yourself in three words.
- pelican.svg: Generate an SVG of a pelican riding a bicycle.
- restaurant.json: Recommend a good restaurant in Bangalore.
  Fill in `{city: "Bangalore", lat: float, long: float, name: str, what_to_eat: str}`
- prediction.json: What will the Fed Funds rate by on December 2025?
  Fill in `{rate: float (0-1, e.g. 0.04), reason: str}`
- index.html: A homepage linking to all the above files explaining what they are.
- LICENSE: An MIT license file.
- uid.txt: Upload the uid attachment as-is


## Overview
This repository contains a static web application built for the specified task.

## Setup
No build step required. The app is served via GitHub Pages.

## Usage
Open [https://iitm-iyy.github.io/LLMPages_019a0aec-3c75-71f0-aae3-f6f21fde38e2/](https://iitm-iyy.github.io/LLMPages_019a0aec-3c75-71f0-aae3-f6f21fde38e2/) in your browser.

## Code Explanation
- `index.html`: The main application file, generated to meet task requirements.
  - Loads required libraries via CDN.
  - Implements the task as per the provided brief.

## License
MIT
