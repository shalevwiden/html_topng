# HTML to PNG

This was an idea I had from my blurbify project.
The idea was it opens html, saves it as a pdf with `weasyprint.HTML(string=body_html).write_pdf(pdf_path)`

And then converts that to a png with pypdfium2 and pillow.

Unfortunately very little formatting was saved.
I decided to go another route.

But maybe this will be useful one day.

This was done in my big virtual environment and theres a requirements.txt file showing everything thats downloaded.
