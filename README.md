# Password Generator

A simple and intuitive password generator built with React and Vite. Generate secure passwords with customizable options to meet your security needs.

## Features

- **Random Password Generation**: Instantly generate random passwords with a single click
- **Adjustable Length**: Control password length from 6 to 100 characters using a slider
- **Include Numbers**: Toggle to add digits (0-9) to your generated passwords
- **Include Special Characters**: Toggle to include special characters (!@#$%^&*()[]) for enhanced security
- **Copy to Clipboard**: One-click copy button to easily copy generated passwords to your clipboard
- **Real-time Generation**: Passwords automatically regenerate whenever you adjust the settings
- **Clean UI**: Modern, dark-themed interface built with Tailwind CSS

## Tech Stack

- **React 19**: Component-based UI framework
- **Vite 8**: Fast build tool and development server
- **Tailwind CSS 4**: Utility-first CSS framework
- **Oxlint**: Fast linter for code quality

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The app will be available at `http://localhost:5174/` (or another port if 5174 is in use).

### Build

```bash
npm run build
```

### Preview

```bash
npm run preview
```

## How to Use

1. Open the app in your browser
2. Adjust the password length using the slider (default: 8 characters)
3. Check the "Numbers" checkbox to include digits
4. Check the "Characters" checkbox to include special characters
5. Click the "Copy" button to copy the password to your clipboard
6. Repeat as needed to generate new passwords

## Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run Oxlint code quality checks
