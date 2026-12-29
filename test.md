

1. Django Generic Views

View | Purpose
ListView | Display multiple database records
DetailView | Display a single database record
CreateView | Create a new database record
UpdateView | Update an existing record
DeleteView | Delete a database record
TemplateView | Display a static/custom HTML page
RedirectView | Redirect to another URL

2. CRUD views (most important)

Suppose your model is:

python

class test_db(models.Model):
    test_db_test_col = models.CharField(max_length=255)

A. CreateView

Create a new record.

python

class DemoCreate(generic.CreateView):
    model = models.test_db
    fields = ["test_db_test_col"]
    template_name = "create.html"
    success_url = "/"

create.html:

django

<form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>

B. UpdateView

Update an existing record.

python

class DemoUpdate(generic.UpdateView):
    model = models.test_db
    fields = ["test_db_test_col"]
    template_name = "update.html"
    success_url = "/"

URL:

python

path("update/<int:pk>/", views.DemoUpdate.as_view()),

HTML:

django

<form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Update</button>
</form>

C. DeleteView

Delete an existing record.

python

class DemoDelete(generic.DeleteView):
    model = models.test_db
    template_name = "delete.html"
    success_url = "/"

URL:

python

path("delete/<int:pk>/", views.DemoDelete.as_view()),

HTML:

django

<form method="POST">
    {% csrf_token %}
    <h3>Are you sure?</h3>
    <button type="submit">Yes, Delete</button>
</form>

3. Other useful views

TemplateView

For displaying a page without needing a database model.

python

class Home(generic.TemplateView):
    template_name = "home.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["message"] = "Hello Django!"
        return context

HTML:

django

{{ message }}

RedirectView

For redirecting users.

python

class HomeRedirect(generic.RedirectView):
    url = "/home/"

4. Complete CRUD overview

Django CRUD cycle

CreateView

Create record

ListView

Show records

UpdateView

Edit record

DeleteView

Remove record

DetailView

Show individual record details

My recommendation: Learn these five first:

1. ListView
2. DetailView
3. CreateView
4. UpdateView
5. DeleteView

These five cover most basic Django database CRUD applications.


{{ form.as_p }} – renders fields inside paragraphs.

{{ form.as_table }} – renders fields inside table rows.

{{ form.as_ul }} – renders fields inside list items.

{{ form.test_db_test_col }} – renders one specific field.



fields = "__all__"