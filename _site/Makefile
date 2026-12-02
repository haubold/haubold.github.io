html = articles.html books.html bookReviews.html index.html research.html teaching.html theses.html
all: $(html)
%.html:	%.md
	bundle exec jekyll build
clean:
	rm -f *.html
