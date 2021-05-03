### Documentation Tool: Sphinx

## Usage of Sphinx:

Sphinx is a feature-packed documentation generator that was originally created for Python. This tool makes it simple to create intelligent and easy-to-understand documentation. It translates a set of plain text source files into various output formats, automatically producing cross-references, indices, etc. Sphinx can generate a series of HTML files, a PDF file (via LaTeX), and much more from a directory containing a bunch of markdown documents
One of Sphinx’s main objectives is easy documentation of objects (in a very general sense) in any domain.


How to install Sphinx?
Please refer to this Installation Process

A bit more details for Sphinx -> Generate Documentation

Example:

def post_comment_create_and_list_view(request):
    """
    This method will create a post request on two separate forms post form and comment form and upon successfull insertion,
    it will update the form and will show in the post content or comment body.
    This method will only load this page if the user is logged in.
       
    :param name: request - used to generate responses(Http) depending on the request that it receives
    :param type: HttpResponse
    :return: returns posts page
    """
    qs = Post.objects.all()
    profile = Profile.objects.get(user=request.user)