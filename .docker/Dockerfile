FROM texlive/texlive:latest

RUN apt-get update && apt-get install -y \
    fonts-open-sans \
    fonts-dejavu \
    fonts-liberation

RUN tlmgr option repository https://mirror.ctan.org/systems/texlive/tlnet && \
    (tlmgr update --self || true) && \
    tlmgr install \
    enumitem \
    titlesec \
    xcharter \
    xcharter-math \
    fontaxes \
    etoolbox \
    xstring \
    geometry \
    fancyhdr \
    xkeyval \
    microtype \
    hyperxmp \
    datetime2 \
    datetime2-english \
    embedfile

WORKDIR /data

ENTRYPOINT ["xelatex"]