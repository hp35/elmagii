#
# Makefile for compilation of a single PDF of the entire series of
# Lecture Notes in Electromagnetic Theory II, Uppsala University,
# 2022--2026.
#
# Copyright (C) 2026 under GPL 3.0, Fredrik Jonsson
#
PROJECT = elmagii-complete
TEX     = tex
MKIDX   = makeindex
DVIPS   = dvips
PS2PDF  = ps2pdf
PDFOPTS =-dAutoRotatePages=/None

LECTNUMS := $(shell printf "%02d " $$(seq 0 12))
LECTURES := $(foreach n,$(LECTNUMS),../lect-$(n)/lecture-$(n).tex)
STRIPPED := $(notdir $(LECTURES:.tex=-strip.tex))

all:
	make clean
	make extract-raw-src
	make replace-initlecture-calls
	make remove-index-calls
	make replace-lecturenumbers
	make replace-lecturesubtitles
	make replace-lecturetitles
	make unhighlight-lectures
	make replace-figure-paths
	make insert-copyright-pages
	make compile-booksrc
	make inline-formulas
	make inline-formula-src
	make inline-worldmap
	make inline-gallery
	make inline-gallery-src
	make inline-examprob
	make inline-fonts
	make inline-misc
	make inline-toc
	make inline-index
	make inline-copyrights
	make inline-frontpage
	make inline-preface
	make compile-book

#
# Don't split the one-liner sed command below, as sed goes absolutely
# havoc with shell commands interpreted within Makefile blocks.
#
extract-raw-src:
	@for file in $(LECTURES); do \
	   base=$$(basename $$file .tex); \
	   strip=$${base}-strip.tex; \
	   echo "Processing $$file → $$strip"; \
	   ( \
	      echo "%%% Begin of auto-extracted text from $$file %%%";\
	      sed -e '/BEGIN OF LOCAL MACROS/,/END OF LOCAL MACROS/{/BEGIN OF LOCAL MACROS/b;/END OF LOCAL MACROS/b;d}' "$$file" | sed 's/\\bye//' ; \
	      echo '\\cleardoublepage';\
	      echo "%%% End of auto-extracted text from $$file %%%";\
	   ) > $$strip; \
	done

replace-initlecture-calls:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing \\initlecture calls in $$input → $$output"; \
	   sed '/BEGIN OF LOCAL/r src/initlecture.tex' $$input > $$output ;\
	   mv $$output $$input; \
	   sed 's/\\initlecture//' $$input > $$output ;\
	   mv $$output $$input; \
	done

remove-index-calls:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Removing \\index calls in $$input → $$output"; \
	   sed '/\\index/d' $$input > $$output ;\
	   mv $$output $$input; \
	done

#
# Extract the values kept by the "\def\lecturenumber{<n>}" definitions, read
# the value into a shell variable and replace all subsequent occurrences by
# this value explicitly in the TeX source. This rather cumbersome approach
# is needed in order to avoid TeX:s refusal to expand any macro definition
# supplied as a parameter to the "\writenumberedtocentry{}{}{}" call, to the
# generation of entries to the Table of Contents (ToC).
#
replace-lecturenumbers:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   lecnum=$$(sed -n 's/^\\def\\lecturenumber{\([^}]*\)}/\1/p' "$$input"); \
	   echo "Replacing \lecturenumber with $$lecnum in $$input"; \
	   sed -n -e '1,/^\\def\\lecturenumber{[^}]*}/ { p; b }; s/\\lecturenumber/'"$$lecnum"'/g; p' "$$input" > "$$output"; \
	   mv "$$output" "$$input"; \
	done

replace-lecturesubtitles:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing \\lecturetitlesub with \\lecturesubtitle in $$input → $$output"; \
	   sed 's/\\lecturetitlesub/\\lecturesubtitle/g' $$input > $$output; \
	   mv $$output $$input; \
	done

#
# Extract the values kept by the "\def\lecturetitle{<string>}" definitions, read
# the <string> into a shell variable and replace all subsequent occurrences by
# this <string> explicitly in the TeX source. This rather cumbersome approach is
# needed in order to avoid TeX:s refusal to expand any macro definition supplied
# as a parameter to the "\writenumberedtocentry{}{}{}" call, to the generation
# of entries to the Table of Contents (ToC).
#
# Main steps in this title expansion:
#    1. Replace any occurrence of "{\aa}", "{\"a}" "{\"o}", etc. by the
#       corresponding characters "å", "ä", "ö", just to avoid capturing
#       matched braces in titles. (The Perl script alternative turned
#       out to be a real mess.)
#    2. Extract the value of \lecturetitle{<string>}
#    3. Escape backslashes, &, and slashes for sed replacement
#    4. Enclose in braces for replacement
#    5. sed: print lines up to the definition, then replace subsequent
#       \lecturetitle occurrences
#    6. Replace back any occurrence of "å", "ä", "ö" to their TeX-code
#    equivalents "{\aa}", "{\"a}" "{\"o}", etc.
#
replace-lecturetitles:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   sed \
	       -e 's/{\\aa}/å/g' \
	       -e 's/{\\"a}/ä/g' \
	       -e 's/{\\"o}/ö/g' \
	       -e 's/{\\AA}/Å/g' \
	       -e 's/{\\"A}/Ä/g' \
	       -e 's/{\\"O}/Ö/g' \
	    "$$input" > "$$output"; \
	    mv "$$output" "$$input"; \
	    lectit=$$(sed -n 's/^\\def\\lecturetitle{\([^}]*\)}/\1/p' "$$input"); \
	    safe_lectit=$$(printf '%s\n' "$$lectit" | sed -e 's/[&\\/]/\\&/g'); \
	    safe_lectit_braced="{$$safe_lectit}"; \
	    echo "Replacing \\lecturetitle with $$safe_lectit_braced in $$input"; \
	    sed -n -e '1,/^\\def\\lecturetitle{[^}]*}/ { p; b }; s/\\lecturetitle/'"$$safe_lectit_braced"'/g; p' "$$input" > "$$output"; \
	    mv "$$output" "$$input"; \
	   sed \
	       -e 's/å/{\\aa}/g' \
	       -e 's/ä/{\\"a}/g' \
	       -e 's/ö/{\\"o}/g' \
	       -e 's/Å/{\\AA}/g' \
	       -e 's/Ä/{\\"A}/g' \
	       -e 's/Ö/{\\"O}/g' \
	       "$$input" > "$$output"; \
	   mv "$$output" "$$input"; \
	done

#
# Replace any switches enabling the highlighting of text in red. These markers
# are primarily used as my guidance during lectures, and should not be part of
# the compiled collection.
#
unhighlight-lectures:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing \\newif\\ifcolors with \\newif\\ifcolors\\colorsenabled{0} in $$input → $$output"; \
	   sed 's/\\newif\\ifcolors/\\newif\\ifcolors\\colorsenabled{0}/g' $$input > $$output; \
	   mv $$output $$input; \
	done
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing \\colorstrue with \\colorsfalse in $$input → $$output"; \
	   sed 's/\\colorstrue/\\colorsfalse/g' $$input > $$output; \
	   mv $$output $$input; \
	done
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing red with black in $$input → $$output"; \
	   sed 's/\def\red#1{\ifcolors{\color{red}#1}\else#1\fi\ignorespaces}/\def\red#1{\ifcolors{\color{black}#1}\else#1\fi\ignorespaces}/g' $$input > $$output; \
	   mv $$output $$input; \
	done

#
# Correct all paths to illustrations to the respective lecture directory.
#
replace-figure-paths:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Replacing figure paths in $$input → $$output"; \
	   sed 's|\\epsfig{|\\epsfig{../lect-'$$n'/|g'\
	      $$input > $$output ;\
	   mv $$output $$input; \
	   sed 's|\\epsfbox{|\\epsfbox{../lect-'$$n'/|g'\
	      $$input > $$output ;\
	   mv $$output $$input; \
	   sed 's|\\epsfbox{potentials/|\\epsfbox{../lect-'$$n'/potentials/|g'\
	      $$input > $$output ;\
	   mv $$output $$input; \
	   sed 's|\\epsfbox{multipoles/|\\epsfbox{../lect-'$$n'/multipoles/|g'\
	         $$input > $$output ;\
	   mv $$output $$input; \
	done

#
# Insert copyright pages after the preamble page of every single lecture.
#
insert-copyright-pages:
	@for n in $(LECTNUMS); do \
	   input=lecture-$$n-strip.tex; \
	   output=lecture-$$n-tmp.tex; \
	   echo "Inserting copyright pages in $$input → $$output"; \
	   sed '0,/^%[-]* END OF PREAMBLE [-]*$$/s#^%[-]* END OF PREAMBLE [-]*$$#\\vfill\\eject\\copyrights#' $$input > $$output; \
	   mv $$output $$input; \
	done

#
# Initialize the project by copying the main.tex file, containing the
# frontmatter, index definitions, table of contents blocks, etc., to an
# empty skeleton which we soon will fill and stream-edit to the complete
# TeX source for all lectures in a single document.
#
compile-booksrc:
	cp src/main.tex $(PROJECT).tex
	@for n in $(LECTNUMS); do \
		cat lecture-$$n-strip.tex >> $(PROJECT).tex; \
	done
	@echo '\\index' >> $(PROJECT).tex
	@echo '\\bye' >> $(PROJECT).tex

#
# Replace the inclusion '\input ../formulas/formulas-twocolumn.tex' by
# incorporating the file contents of the file instead. This way,
# we obtain a more self-consistent master TeX file for compilation.
#
inline-formulas:
	@INSERT=../formulas/formulas-twocol.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../formulas/formulas-twocol.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/formulas\/formulas-twocol\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input ../formulas/src/formulas.tex' by
# incorporating the file contents of the file instead. This way,
# we obtain a more self-consistent master TeX file for compilation.
#
inline-formula-src:
	@INSERT=../formulas/src/formulas.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../formulas/src/formulas.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/formulas\/src\/formulas\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input ../worldmap/src/worldmap-src.tex' by
# incorporating the file contents of the file instead. This way,
# we obtain a more self-consistent master TeX file for compilation.
#
inline-worldmap:
	@INSERT=../worldmap/src/worldmap-src.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../worldmap/src/worldmap-src.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/worldmap\/src\/worldmap-src\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input ../gallery/src/portrait.tex' by
# incorporating the file contents of the file instead. This way,
# we obtain a more self-consistent master TeX file for compilation.
#
inline-gallery:
	@INSERT=../gallery/src/portrait.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../gallery/src/portrait.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/gallery\/src\/portrait\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input ../gallery/src/portrait-src.tex' by
# incorporating the file contents of the file instead. This way,
# we obtain a more self-consistent master TeX file for compilation.
#
inline-gallery-src:
	@INSERT=../gallery/src/gallery-src.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../gallery/src/gallery-src.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/gallery\/src\/gallery-src\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input ../examprob/src/examprob-src.tex' by
# incorporating the file contents of the file instead. This way, we
# obtain a more self-consistent master TeX file for compilation.
#
inline-examprob:
	@INSERT=../examprob/src/examprob-src.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input ../examprob/src/examprob-src.tex by content";\
	awk ' \
	   /\\input[[:space:]]+\.\.\/examprob\/src\/examprob-src\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/fonts.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-fonts:
	@INSERT=./src/fonts.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/fonts.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/fonts\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/misc.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-misc:
	@INSERT=./src/misc.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/misc.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/misc\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT";\
	echo "Replacing red with black in $$INPUT → $$OUTPUT"; \
	sed 's/\\color{red}/\\color{black}/g' "$$INPUT" > "$$OUTPUT"; \
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/toc.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-toc:
	@INSERT=./src/toc.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/toc.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/toc\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/index.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-index:
	@INSERT=./src/index.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/index.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/index\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/copyrights.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-copyrights:
	@INSERT=./src/copyrights.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/copyrights.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/copyrights\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/frontpage.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-frontpage:
	@INSERT=./src/frontpage.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/frontpage.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/frontpage\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Replace the inclusion '\input src/preface.tex' by incorporating the file
# contents of the file instead. This way, we obtain a more self-consistent
# master TeX file for compilation.
#
inline-preface:
	@INSERT=./src/preface.tex;\
	INPUT=$(PROJECT).tex;\
	OUTPUT=$(PROJECT)-tmp.tex;\
	echo "Replacing \\\input src/preface.tex by content";\
	awk ' \
	   /\\input[[:space:]]+src\/preface\.tex/ { \
	      while ((getline line < "'"$$INSERT"'") > 0) print line; \
	         close("'"$$INSERT"'"); \
	         next; \
	   } \
	   { print } \
	' "$$INPUT" > "$$OUTPUT";\
	mv "$$OUTPUT" "$$INPUT"

#
# Compile the entire project (plain TeX) as extracted by the steps above.
#
compile-book:
	$(TEX) $(PROJECT).tex
	$(MKIDX) $(PROJECT).idx
	$(TEX) $(PROJECT).tex
	@echo "DVI file for $(PROJECT).tex written to $(PROJECT).dvi."
	$(DVIPS) -D1200 -ta4 $(PROJECT).dvi -o $(PROJECT).ps
	@echo "PostScript file for $(PROJECT).dvi written to $(PROJECT).ps."
	@$(PS2PDF) $(PDFOPTS) $(PROJECT).ps $(PROJECT).pdf
	@echo "PDF file for $(PROJECT).ps written to $(PROJECT).pdf."

recompile-all-from-scratch:
	make clean
	@for n in $(LECTNUMS); do \
	   targetdir=../lect-$$n; \
	   make clean -C $$targetdir ;\
	   make -C $$targetdir ;\
	done
	make

texchars:
	@for f in 'src/main.tex'; do \
	   echo "Converting Swedish Unicode chars in $$f to TeX codes." ;\
	   ../lect-01/macros/se-texchars.sh $$f > tmp.tex ;\
	   mv tmp.tex $$f ;\
	   echo "Reload $$f to incorporate the changes." ;\
	done

#
# Just out of curiosity, compile a frequency count of words present in
# the entire source for the Lecture Notes.
#
wfreq:
	@echo "Word frequencies in $(PROJECT).tex (as per "`date`"): "
	@cat $(PROJECT).tex | awk '\
	BEGIN {\
	    FS="[^a-zA-Z]+";\
	}\
	{\
	    for (i=1; i<=NF; i++)\
	        words[ tolower($$i) ]++ \
	}\
	END {\
	    for (i in words)\
	        print "\""i"\":", words[i], "times" \
	}' | sort -k 2n | tail -n 40

clean:
	rm -Rf *~ *.tex *.log *.idx *.ilg *.ind *.dvi *.ps $(PROJECT).*
	make clean -C src
