# Three.js Quick Start Guide

This project contains a simple `index.html` file with a basic Three.js scene.

To view it, you need to serve the file from a local web server because modern browsers restrict loading modules (`import * as THREE from 'three'`) directly from the local file system for security reasons (`file:///...`).

Here are three easy ways to start a local server.

---

## Option 1: Serve with Node.js

Use the `http-server` package, a simple command-line HTTP server.

1.  **Install Node.js**: If you don't have it, download and install it from [nodejs.org](https://nodejs.org/). This will also install `npm` (Node Package Manager).

2.  **Install `http-server`**: Open your terminal or command prompt and run this command to install the package globally:
    ```bash
    npm install --global http-server
    ```

3.  **Start the Server**: In your terminal, navigate to the directory where you saved `index.html` and run:
    ```bash
    http-server .
    ```

4.  **View in Browser**: Open your web browser and go to the URL provided in the terminal, which is usually: **`http://localhost:8080`**

---

## Option 2: Serve with Deno

Deno has a convenient built-in file server in its standard library.

1.  **Install Deno**: If you don't have it, follow the installation instructions on the [deno.land](https://deno.land/) website.

2.  **Start the Server**: Open your terminal, navigate to the project directory, and run the following command. This fetches and runs the file server script:
    ```bash
    deno run --allow-sys --allow-net --allow-read https://deno.land/std/http/file_server.ts
    ```

3.  **View in Browser**: Open your web browser and go to the default Deno server URL: **`http://localhost:4507`**

---

## Option 3: Serve with Python

If you have Python installed, you can use its built-in simple HTTP server.

1.  **Check Python Installation**: Most macOS and Linux systems have Python pre-installed. For Windows, you can install it from [python.org](https://www.python.org/).

2.  **Start the Server**: Open your terminal, navigate to the project directory, and run the command corresponding to your Python version.

    *   **For Python 3:**
        ```bash
        python -m http.server
        ```

    *   **For Python 2 (if you have an older system):**
        ```bash
        python -m SimpleHTTPServer
        ```

3.  **View in Browser**: Open your web browser and go to the default Python server URL: **`http://localhost:8000`**