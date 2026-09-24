vi har en heder med logo og en h1 og basket / i basket skal der være tekst og et img i /

  FUNKTION lavHeader()

    // hent stedet hvor headeren skal sættes ind
    FIND container i DOM

    // header
    OPRET header-element

    // logo
    OPRET img-element (logo)
      SÆT src = sti til logo
      SÆT alt = "Logo"
    TILFØJ logo til header

    // h1
    OPRET h1-element
      SÆT tekst = "Overskrift"
    TILFØJ h1 til header

    // basket
    OPRET div-element (basket)
      OPRET tekst-element (span)
        SÆT tekst = "Kurv"
      OPRET img-element (kurv-ikon)
        SÆT src = sti til kurv-ikon
        SÆT alt = "Kurv"
      TILFØJ tekst til basket
      TILFØJ ikon til basket
    TILFØJ basket til header

    // sæt det hele ind på siden
    TILFØJ header til container

  SLUT FUNKTION

  EKSPORTER lavHeader

så har vi et filter med knapper og tekst / den skal kunne filter ting /
så har vi en dropdown med tekst / der skal en onclick på /
og vi har en footer med tekst og knapper /
