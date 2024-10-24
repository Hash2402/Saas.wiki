# Code Explanation

The Image Label Detection Application consists of two main files: `server.js` and `index.html`.

## server.js

- **Express Setup**: The server is created using Express to manage routing and middleware.
- **Multer Configuration**: Multer is used to handle file uploads, storing images in memory.
- **Google Cloud Vision API**: An instance of `ImageAnnotatorClient` is created to send images for label detection.
- **Endpoints**:
  - **GET /**: Serves the HTML form for image upload.
  - **POST /upload**: Processes the uploaded image, sends it to the Vision API, and returns detected labels.

### Example Code Snippet

```javascript
app.post('/upload', upload.single('image'), async (req, res) => {
    try {
        const [result] = await client.labelDetection({ image: { content: req.file.buffer } });
        const labels = result.labelAnnotations.map(label => label.description);
        res.json({ labels, imageUrl: `data:${req.file.mimetype};base64,${req.file.buffer.toString('base64')}` });
    } catch (error) {
        console.error('Error detecting labels:', error);
        res.status(500).json({ error: 'Failed to detect labels' });
    }
});
