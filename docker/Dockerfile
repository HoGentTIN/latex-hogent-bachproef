FROM debian:13

RUN apt-get update && apt-get install -y \
    biber \
    git \
    latexmk \
    python3-pygments \
    texlive-bibtex-extra \
    texlive-lang-european \
    texlive-latex-base \
    texlive-latex-extra \
    texlive-xetex \
    && rm -rf /var/lib/apt/lists/*
COPY fonts/ /usr/share/fonts/opentype
RUN fc-cache -f -v
