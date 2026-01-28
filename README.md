Logic Quiz App (Flutter)

This is a business-focused logic quiz app built using Flutter. The app presents real-world problems faced by small local businesses and asks users to choose the most helpful mobile app feature as a solution. It includes animations, a timer, instant feedback, and a final score screen.

App Purpose

The goal of the app is to apply logical thinking to real business situations. Each question is based on a realistic problem that a mobile application could solve, helping users understand how apps can support everyday services.

Features

Slide and fade animations between questions

Animated color feedback for correct and incorrect answers

15-second countdown timer per question

Automatic answer lock when time runs out

Progress bar showing quiz completion

Final score display

Restart quiz option

Bright gradient UI with high-contrast text

App Structure

Start View
Displays the title and a “Start Quiz” button.

Quiz View
Shows:

A personalized question about a real business or service

Four multiple-choice answers

Countdown timer

Progress indicator

After answering:

Answer buttons are disabled

Correct answer is highlighted

“Next” button appears

End View
Displays final score and a restart button.

Quiz Content

The quiz includes questions based on real-life style businesses such as:

Sari-sari store

Laundry shop

Dental clinic

Carinderia (food service)

Computer repair shop

Each question asks which mobile app feature would best solve a specific business problem.

Technologies Used

Flutter

Dart

AnimationController

SlideTransition

FadeTransition

Timer (for countdown logic)

Personalized Question Requirement

Business/service name: Tita Rose Sari-Sari Store
City/municipality: Quezon City
Problem the app solves: The store can run out of popular items without noticing. An inventory stock alert system helps monitor product levels and avoid shortages.
