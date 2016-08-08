<sub>This page **Contributing** is only in [my hynekcer/django-salesforce](https://github.com/hynekcer/django-salesforce/) repository.</sub>

Any patches to master [django-salesforce](https://github.com/django-salesforce/django-salesforce/) are welcome. I will usually fix other people's code by my next commit to preserve following rules after all my commits:

My code style that is similar to Django style:
- [PEP 8 guide](https://www.python.org/dev/peps/pep-0008/) (adopted gradually)
- Maximal line length 119 if sometimes helpful for readability, 79 is mostly the best readable length. About 100 is fine and never a reason for edit.
- Four spaces indent, no tabs in Python. Hanging indents under opening parenthesis are nice for multi-line commands, even they are not at multiples of four spaces.
- A new code is checked by Flake8 and thinking about the red. Style of an old code is being fixed slowly, only there where I don't have any waiting prepared patches.

More about my style:
- I never combine extensive trivial changes (like code move or code style linting) into one commit with anything unrelated complicated.
- If I see something omitted before sending a pull request, I squash the fix commit with the right fixed commit, so that all tests pass on every commit. (I test by [tox](https://tox.readthedocs.io/), see the tox.ini) If not possible to easily fix a bug, I decorate the test by `@expectedFailureIf(QUIET_KNOWN_BUGS)`, so that unexpected bugs and all bugs can be easily caught.
- Any code in this repository (hynekcer/django-salesforce) can be frequently rewritten (deleted), until a pull request has been sent to the master repository or a link has been written anywhere by me. That's better for the increasing quality and good enough for transparency.
- (A accepted this code style because the life time of one half of code is approximately two years, given by the time plan of supported Django releases and every code should be possible to be safely removed later together.)

I hope it can be useful for reading my new code.