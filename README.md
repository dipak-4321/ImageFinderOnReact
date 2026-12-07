# 📸 Image Finder – React & Unsplash API

A modern and responsive Image Finder application built using **React.js**, **Tailwind CSS**, and the **Unsplash API**. This application allows users to search for images by entering keywords and explore beautiful, high-quality photos directly from Unsplash.

## 🚀 Project Overview

Image Finder is a photo-searching application that fetches images from the Unsplash API based on user input. Users can search for different categories of images, explore search results, load more images, and download their favorite photos.

The application provides a clean and attractive interface with responsive image grids, smooth hover effects, and a loading animation.

## ✨ Features

- 📸 **Image Search:** Search for images using different keywords.
- 🌐 **Unsplash API Integration:** Fetch high-quality images directly from Unsplash.
- 🔍 **Dynamic Search:** Search for any image category or topic.
- 🖼️ **Image Gallery:** Display images in an attractive grid layout.
- ➕ **Load More Images:** Fetch additional images using pagination.
- ⬇️ **Download Images:** Open the Unsplash download link for selected images.
- ⚡ **Axios Integration:** Fetch image data using HTTP GET requests.
- 🔄 **Loading Animation:** Display a Helix loader while images are being fetched.
- 🎨 **Modern UI:** Attractive design with a fuchsia color theme.
- 📱 **Responsive Design:** Different grid layouts for desktop, tablet, and mobile devices.
- ✨ **Hover Effects:** Interactive image scaling and border effects.
- ⌨️ **Enter Key Support:** Search for images by pressing the Enter key.

## 🛠️ Technologies Used

| Technology        | Purpose                                |
| ----------------- | -------------------------------------- |
| React.js          | Building the user interface            |
| JavaScript (ES6+) | Application logic and functionality    |
| Tailwind CSS      | Styling and responsive layouts         |
| Axios             | Fetching images from the API           |
| Unsplash API      | Providing high-quality images          |
| LDRS React        | Displaying the Helix loading animation |
| HTML5             | Structuring the application            |
| CSS3              | Additional styling                     |

## 📦 NPM Packages

Install the required dependencies:

```bash
npm install axios
npm install ldrs
```

Other dependencies include React, React DOM, and Tailwind CSS.

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd your-project-folder
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure the Unsplash API**

- Visit [Unsplash Developers](https://unsplash.com/developers).
- Register or log in to your Unsplash account.
- Create an application.
- Generate your Access Key.
- Configure the API key in your application.

**5. Start the development server**

```bash
npm run dev
```

**6. Open in your browser**

Visit the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🔑 API Configuration

This project uses the Unsplash API to search for photos.

**API Endpoint:**

```text
https://api.unsplash.com/search/photos
```

**Request Parameters:**

| Parameter  | Description                        |
| ---------- | ---------------------------------- |
| `query`    | Search keyword entered by the user |
| `page`     | Current page number                |
| `per_page` | Number of images per page (12)     |

**Authorization Header:**

```javascript
headers: {
  Authorization: `Client-ID ${API_KEY}`
}
```

**Example API Request:**

```javascript
axios.get("https://api.unsplash.com/search/photos", {
  headers: {
    Authorization: `Client-ID ${API_KEY}`
  },
  params: {
    query: "nature",
    page: 1,
    per_page: 12
  }
});
```

**Important:** Do not commit private API credentials to a public GitHub repository. For production use, consider moving API requests to a backend server and protecting credentials with environment variables.

## 📂 Project Structure

```text
Image-Finder/
│
├── public/
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

## 🖥️ How It Works

1. The application initially searches for images using the default keyword `nature`.
2. The user enters a keyword in the search input.
3. The user clicks the Search button or presses Enter.
4. React updates the search query and resets the previous images and page number.
5. Axios sends a GET request to the Unsplash API.
6. Unsplash returns image information in JSON format.
7. React displays the returned images in a responsive grid.
8. The user can click Load More to fetch additional images.
9. The user can click Download to open the corresponding Unsplash download link.

## 🔄 Pagination System

The application uses pagination to load images in smaller groups instead of fetching everything at once.

- Default page: `1`
- Images per request: `12`
- Load More: Increases the page number and fetches the next set of images.
- Previous images remain displayed while new images are added.

## 🔮 Future Improvements

- [ ] Add image preview functionality.
- [ ] Add category-based search filters.
- [ ] Add a download button with proper Unsplash download tracking.
- [ ] Add a favorite images feature.
- [ ] Add dark and light themes.
- [ ] Add image details and photographer information.
- [ ] Add error messages for invalid searches.
- [ ] Improve loading animation and empty search results.
- [ ] Add infinite scrolling.

## 👨‍💻 Author

**Dipak Sah**

If you like this project, don't forget to give it a ⭐ on GitHub!

---

⭐ **Built with React.js and Unsplash API.**
