
# 🧠 CLIP Image Search (Text-to-Image Similarity in Colab)

This project demonstrates a **basic semantic image search** using **OpenAI’s CLIP model** via **Hugging Face Transformers**.  
It runs entirely inside **Google Colab** — no API keys, no paid services.  

Given a **text query** (e.g., “person with tape and cap”), the script finds and displays the **most similar image** from a small image set based on **cosine similarity of embeddings**.

---

## 🚀 What We’re Doing

1. **Load a pretrained CLIP model** (`openai/clip-vit-base-patch32`)  
   - CLIP = *Contrastive Language–Image Pretraining*  
   - It can understand both text and image content by mapping them into a shared numeric space.

2. **Generate embeddings**
   - Each image and your text query are converted into high-dimensional vectors (lists of numbers).  
   - Vectors that are closer (higher cosine similarity) represent semantically similar content.

3. **Compare embeddings**
   - The script measures cosine similarity between your query and all images.  
   - The image with the highest similarity is shown as the **Top-1 match**.

4. **Display result**
   - The matched image appears inline in Colab, along with its cosine similarity score.

---

## 🧰 Tools & Libraries Used

| Tool / Library | Purpose |
|-----------------|----------|
| **Transformers (Hugging Face)** | Loads and runs the CLIP model (`openai/clip-vit-base-patch32`) |
| **Torch (PyTorch)** | Provides tensor operations and GPU acceleration |
| **Pillow (PIL)** | Image loading and resizing |
| **Requests** | Fetches images from URLs |
| **NumPy** | Vector math (normalization and cosine similarity) |
| **IPython.display** | Displays image previews inline in Colab |

---

## 💻 How to Run in Google Colab

### 1️⃣ Install dependencies
Run this cell first:
```python
!pip install -q "transformers>=4.44" torch pillow numpy requests
````

### 2️⃣ Paste the main script

Copy and run the **Python script** (the `Top-1 image match with CLIP` code).
It will:

* Load the CLIP model
* Embed your sample images
* Prompt you for a text query

### 3️⃣ Enter your query

When asked:

```
Enter your search query:
```

Type something like:

```
person with tape and cap
```

### 4️⃣ See the result

The notebook prints the top image filename, cosine score, and displays the matched image inline.

---

## 🧩 Customization

* **Add your own images:**

  ```python
  IMAGE_SOURCES = {
      "my_photo.jpg": "https://example.com/my_photo.jpg",
      "local_file.jpg": "/content/local_file.jpg"
  }
  ```

* **Change model for better accuracy (larger):**

  ```python
  MODEL_NAME = "openai/clip-vit-large-patch14"
  ```

* **Change number of results:**
  Modify the `best_match()` or add ranking to show Top-K instead of Top-1.

---

## 📘 Example Output

```
Enter your search query: person with tape and cap

Best match for: 'person with tape and cap'
→ ADV_college-of-science_2.jpg  (cosine=0.2057)
```

…and the corresponding image appears below.

---

## 🧾 Summary

This simple notebook shows how **image–text embeddings** can be used for:

* semantic image search
* visual classification
* content retrieval

It’s an accessible starting point for experimenting with **multimodal AI** in Python — all with free Colab tools and open models.

```

---

This version clearly lists **tools**, **purpose**, **workflow**, **setup steps**, and an **example output**, making it perfect for direct README usage in GitHub or Colab.
```
