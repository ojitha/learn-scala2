blogsSources := 2025-07-25-Scala-basics \
	2025-07-25-Scala-Collections \
    2025-10-24-Scala2Closures \
    2025-10-26-Scala2-Functors \
    2025-10-27-Scala-2-Collections \
    2025-10-31-Functional-Programming-Abstractions-in-Scala

BLOG_IMAGES_DIR ?= $(HOME)/Github/blog/assets/images
BLOG_IMAGES_URL := https://raw.githubusercontent.com/ojitha/blog/master/assets/images

source += $(blogsSources)

files := $(foreach wrd,$(source),$(wrd).md)
all: $(files)

$(files): %.md: %.ipynb custom_markdown.tpl Makefile
	@echo "Converting $< -> $@"
	@set -e; \
	build_dir=$$(mktemp -d "$${TMPDIR:-/tmp}/blog-nbconvert.XXXXXX"); \
	trap 'rm -rf "$$build_dir"' EXIT; \
	(cd .. && jupyter nbconvert --HTMLExporter.sanitize_html=true "blogs/$<" --to markdown \
		--template-file=blogs/custom_markdown.tpl \
		--TagRemovePreprocessor.remove_input_tags="['remove_input','remove_output']" \
		--output-dir="$$build_dir" \
		--NbConvertApp.output_files_dir=./nbconvert-assets \
		--ExtractOutputPreprocessor.output_filename_template='fig_{index}{extension}'); \
	sed -E \
		-e 's#(!\[[^]]*\]\()\./nbconvert-assets/#\1$(BLOG_IMAGES_URL)/$*/#g' \
		-e 's#(!\[[^]]*\]\()[^)]*/blog/assets/images/#\1$(BLOG_IMAGES_URL)/#g' \
		-e 's/\x1B\[[0-9;]*[mK]//g' \
		-e 's#(!\[[^]]*\]\(|<img[^>]* src=")\.?/assets/images/#\1$(BLOG_IMAGES_URL)/#g' \
		"$$build_dir/$@" > "$$build_dir/processed.md"; \
	awk '/^{% raw %}$$/ {in_raw=1} in_raw==1 {gsub(/</, "\\&lt;"); gsub(/>/, "\\&gt;")} /^{% endraw %}$$/ {in_raw=0} {print}' \
		"$$build_dir/processed.md" > "$$build_dir/finished.md"; \
	if [ -d "$$build_dir/nbconvert-assets" ]; then \
		mkdir -p "$(BLOG_IMAGES_DIR)/$*"; \
		rsync -rc "$$build_dir/nbconvert-assets/" "$(BLOG_IMAGES_DIR)/$*/"; \
	fi; \
	mv "$$build_dir/finished.md" "$@"

cleanmarkdown = $(shell rm $1.md)	

# Clean target
clean:
	@echo "cleaning ..."
	$(foreach element,$(blogsSources),$(eval $(call cleanmarkdown,$(element))))
