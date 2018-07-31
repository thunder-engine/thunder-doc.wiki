1. pip install sphinx
2. pip install sphinx_rtd_theme
3. pip install sphinx-intl
4. sphinx-quickstart // (Optional) for new documentation repository
5. make gettext
6. sphinx-intl update -l fr // For the French language
7. Do translation
8. sphinx-intl build
9. make html -e SPHINXOPTS="-D language='ja'"
