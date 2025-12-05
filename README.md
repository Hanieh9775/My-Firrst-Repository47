import os
import base64
from flask import Flask, request, render_template_string
import openai
from PyPDF2 import PdfReader

app = Flask(__name__)
openai.api_key = "YOUR_API_KEY_HERE"

HTML = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>AI Document Q&A</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 40px; background: #f4f4f4; }
        .box { background: white; padding: 30px; width: 750px; margin: auto;
               border-radius: 10px; box-shadow: 0 0 12px rgba(0,0,0,0.1); }
        input[type="file"], input[type="text"] { width: 100%; padding: 12px; margin-bottom: 12px; }
        button { padding: 12px 20px; background: #006cff; color: white; border: none;
                 border-radius: 8px; cursor: pointer; }
        button:hover { background: #004ec9; }
        .result { margin-top: 20px; background: #eef3ff; padding: 20px; border-radius: 8px; }
    </style>
</head>
<body>
    <div class="box">
        <h1>AI Document Q&A</h1>
        <form method="POST" enctype="multipart/form-data">
            <input type="file" name="pdf" accept="application/pdf" required>
            <input type="text" name="question" placeholder="Ask a question about the document..." required>
            <button type="submit">Ask</button>
        </form>

        {% if answer %}
            <div class="result">
                <h3>Answer:</h3>
                <p>{{ answer }}</p>
            </div>
        {% endif %}
    </div>
</body>
</html>
"""

def extract_text_from_pdf(file_bytes):
    with open("temp.pdf", "wb") as f:
        f.write(file_bytes)
    reader = PdfReader("temp.pdf")
    text = ""
    for page in reader.pages:
        text += page.extract_text() or ""
    return text

def ask_ai(document_text, question):
    prompt = f"""
You are an AI assistant. The user uploaded a document. Use ONLY the document text to answer.
Document text:
\"\"\"
{document_text}
\"\"\"

User question: {question}
Answer clearly and accurately.
"""
    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    return response["choices"][0]["message"]["content"]

@app.route("/", methods=["GET", "POST"])
def home():
    answer = None

    if request.method == "POST":
        pdf_file = request.files["pdf"]
        question = request.form["question"]

        pdf_bytes = pdf_file.read()
        text = extract_text_from_pdf(pdf_bytes)
        answer = ask_ai(text, question)

    return render_template_string(HTML, answer=answer)

if __name__ == "__main__":
    app.run(debug=True)
