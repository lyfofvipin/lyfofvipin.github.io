---
date: '2025-09-24'
tags:
- django
- python
- media-files
- forms
title: Images and Media Files in Django

---

# Images and Media Files in Django

Websites often let users upload files, such as profile photos, course images or resumes. Django calls these **media files**.

## 1. Static Files vs Media Files

Both are files sent to the browser, but they come from different places. **Static files** are part of our code and are added by the developer. **Media files** are uploaded while the website is running, so we don't know them in advance.

| Static Files | Media Files |
| --- | --- |
| Added by developers | Uploaded by users or admins |
| CSS, JavaScript, logos | Photos, documents |
| `STATIC_URL` | `MEDIA_URL` |

## 2. How Django Stores a File

The file itself is **not** normally stored inside the database. Django saves it in a folder and stores only its path in the table. This keeps the database small and lets files be served separately.

## 3. Settings

`MEDIA_ROOT` is the folder on the server where uploads are saved. `MEDIA_URL` is the web address used to access them.

```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

For development, add this to the project's `urls.py`:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

This works only when `DEBUG = True`. A live website needs a web server or a storage service for media files.

## 4. Adding an Image Field

`ImageField` accepts images and checks that the file really is one. It needs the **Pillow** library.

```bash
python -m pip install Pillow
```

Add this field to the `Course` model:

```python
image = models.ImageField(upload_to='courses/', blank=True)
```

`upload_to` is a subfolder inside `MEDIA_ROOT`. For other files, such as PDFs, we use `FileField`.

```bash
python manage.py makemigrations
python manage.py migrate
```

## 5. Uploading from a Form

A normal form sends only text. To send files, it needs `enctype="multipart/form-data"`. Django then places the files in `request.FILES`, separate from `request.POST`.

```python
from django import forms
from django.contrib.auth.decorators import login_required
from django.shortcuts import render, redirect
from .models import Course

class CourseImageForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ["course_id", "name", "image"]

@login_required
def upload_course(request):
    form = CourseImageForm(request.POST or None, request.FILES or None)

    if request.method == "POST" and form.is_valid():
        form.save()
        return redirect("courses")

    return render(request, "upload.html", {"form": form})
```

```html
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Upload</button>
</form>
```

Add the route:

```python
path('upload/', views.upload_course, name='upload_course'),
```

## 6. Showing the Image

Asking for the URL of an empty image field raises an error, so we check first.

```html
{% if course.image %}
    <img src="{{ course.image.url }}" alt="{{ course.name }}" width="300">
{% endif %}
```

## 7. Keeping Uploads Safe

Never trust an uploaded file. Allow only the types you need, limit the file size and don't let uploaded files run as code on the server.

## 8. Practical Assignment

1. Add an image field to `Course`.
2. Upload an image from the admin panel.
3. Create your own upload page.
4. Remove `enctype` and observe what happens.
