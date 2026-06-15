# 📸 Picsum Image Gallery

A simple React application that fetches and displays random images from the Picsum Photos API with pagination support.

## 🚀 Features

* Fetch images from the Picsum API
* Display image cards with author names
* Open original image page in a new tab
* Pagination using Previous and Next buttons
* Responsive card layout using Tailwind CSS
* Loading state while fetching data

## 🛠️ Tech Stack

* React
* Axios
* Tailwind CSS
* Picsum Photos API

## 📂 Project Structure

```text
src/
│
├── components/
│   └── Card.jsx
│
├── App.jsx
│
└── main.jsx
```

## 📦 Installation

Clone the repository:

```bash
git clone <your-repository-url>
```

Navigate to the project folder:

```bash
cd <16-Gallary-Project>
```

Install dependencies:

```bash
npm install
```

Install Axios:

```bash
npm install axios
```

Start the development server:

```bash
npm run dev
```

## 🔗 API Used

Picsum Photos API:

```text
https://picsum.photos/v2/list?page=1&limit=10
```

Example request:

```javascript
const response = await axios.get(
  `https://picsum.photos/v2/list?page=${index}&limit=10`
);
```

## 🎯 How It Works

1. The application loads and fetches images from the Picsum API.
2. Images are displayed as cards.
3. Each card shows:

   * Image
   * Author Name
4. Clicking a card opens the image source page.
5. Users can navigate between pages using Previous and Next buttons.



## 🔮 Future Improvements

* Infinite scrolling
* Search by author
* Image download option
* Favorites feature
* Dark/Light mode toggle
* Skeleton loaders

## 👨‍💻 Author

Amey Karoo

Built with React, Axios, and Tailwind CSS.
