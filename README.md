# NewsApp

## Overview

NewsApp is a web application developed using **React.js** that provides users with the latest news headlines across various categories. The application fetches real-time data from an external news API and presents it in a user-friendly interface with smooth infinite scrolling.

## Features

* Displays top headlines from multiple categories such as Business, Entertainment, Health, Science, Sports, and Technology
* Infinite scrolling for continuous news loading
* Responsive user interface
* Loading indicators during data fetching
* Category-based navigation

## Technologies Used

* **React.js**
* **JavaScript (ES6)**
* **Bootstrap**
* **NewsAPI**
* **React Infinite Scroll Component**
* **React Top Loading Bar**

## Project Structure

```id="v3sl5z"
newsapp
│
├── public
│   └── index.html
│
├── src
│   ├── components
│   │   ├── Navbar.js
│   │   ├── News.js
│   │   ├── NewsItem.js
│   │   └── Spinner.js
│   │
│   ├── App.js
│   ├── index.js
│   └── App.css
│
├── package.json
└── README.md
```

## Installation and Setup

1. Clone the repository:

```id="yk84lr"
git clone https://github.com/GauriBerad/newsapp.git
```

2. Navigate to the project directory:

```id="mk7pe6"
cd newsapp
```

3. Install dependencies:

```id="o4uy4k"
npm install
```

4. Start the development server:

```id="jfg2m6"
npm start
```

The application will run locally at:

```id="g7nqei"
http://localhost:3000
```

## Environment Variables

Create a `.env.local` file in the root directory and add your API key:

```id="7h6bsp"
REACT_APP_NEWS_API=your_api_key_here
```

## API Integration

The application uses the NewsAPI service to fetch real-time news data.

## Author

Gauri Berad

GitHub: https://github.com/GauriBerad

## License

This project is intended for educational purposes and personal learning.


