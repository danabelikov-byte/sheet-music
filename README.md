# sheet-music
Sheet music by danabelikov-byte
\version "2.22.1"

\header {
  title = "Phantsama: Un Fidelio"
  composer = "777"
  tagline = "ITER FACIT"
}

\score {
  \new PianoStaff <<
    \new Staff = "right" {
      \clef treble
      \time 4/4
      \key c \major
      
      % MOVEMENT I: POCO AGITATO
      \tempo "Poco agitato"
      e'8-.\p( g'-. a'-. g'-. e'-. g'-. a'-. g'-.) |
      f'8-.( a'-. c''-. a'-. f'-. a'-. c''-. a'-.) |
      e'4( g' a' c'') |
      b'2( a') \! | 

      \tempo "Presto"
      c''16-.\f b'-. a'-. g'-. a'-. b'-. c''-. d''-. |
      e''8-. c''-. g'-. e'-. c'-. e'-. g'-. c''-. |
      b'16-. a'-. g'-. f'-. g'-. a'-. b'-. c''-. |
      g'1 \> | 

      % MOVEMENT II: LARGO E SOSTENUTO
      \tempo "Largo e sostenuto"
      a'2\mp( g') | f'1 | a'2( g') | e'1 \! |

      % MOVEMENT III: DEFORMATO
      \tempo "Largo, deformato"
      g'4~\mf g'8 f' e'4 r |
      a'2~\> a'8 g' f' e' |
      r4 e'\p f'2 | g'1 |

      % MOVEMENT IV: CANTABILE
      \key dis \major
      \tempo "Cantabile"
      ais'4\p^\markup { \italic "dolce" } ( dis'' gis'' fis'' ) |
      dis''2 ( cisis'' ) |
      ais'4 ( bis' dis'' gis'' ) |
      dis''1 \fermata | 

      % MOVEMENT V: LARGO ADAGIO
      \key a \major
      \tempo "Largo Adagio"
      << { e''2\p( fis''4. d''8) | cis''2( b'4) r | e''2( gis''4 a''8. b''16) | a''1 | }
         \\
         { a'4 cis'' d'' b' | a'2 gis' | a'4 b' d''2 | cis''1 | } >>

      % MOVEMENT VI: RONDO POVERO
      \key a \minor
      \tempo "Lento, colore elegante"
      a'1_\markup { \italic "legato e semplice" } | 
      b'1 | 
      c''2 b'4. a'8 | 
      a'1 |

      % MOVEMENT VII: UN FIDELIO
      \key b \minor
      \tempo "Largo, un poco Rondo"
      b'4\p( cis''8. d''16) b'4( e''8. d''16) |
      b'4( fis''8. e''16) d''8.( cis''16 b'4) |
      \tempo "Patetico con suspirio"
      \slurDashDot
      fis'8.([ \f r16 e'8.]) r16 d'8.([ r16 cis'8.]) r16 |
      \tempo "Più mosso (fuoco)"
      <b d' fis' b'>4\ff <cis' e' ais'> <d' fis' b'> <e' g' cis''> |
      <fis' b' d''>2 <fis' ais' cis''> |
      <b d' fis' b'>1 \fermata |
    }

    \new Staff = "left" {
      \clef bass
      \key c \major
      c,8\sustainOn g c' g r g c' g\sustainOff |
      f,8\sustainOn c f' c r c' a f\sustainOff |
      e,8\sustainOn b e' b r c' b a\sustainOff |
      g,1 |

      c,8 g c' g r g c' g |
      a,8 e a' e r e' c a |
      g,8 d g' d r f e d |
      g,1 |

      f,8\sustainOn c f' c r c' a f\sustainOff |
      f,1 | f,8\sustainOn c f' c r c' a f\sustainOff | e,1 |

      g,8 d g' d r2 | a,2~ a,8 g f e | r2 f, | g,1 |

      \key dis \major
      dis,8\sustainOn ais dis' ais r ais' gis dis |
      bis,8 fis bis' fis r ais' gis dis |
      ais,2 eis | dis,1\sustainOff |

      \key a \major
      \tuplet 6/4 4 { a,16\mf( cis e a cis' e') a,16( d fis a d' fis') a,16( cis e a cis' e') a,16( d fis a d' fis') | }
      <a,, a,>1 |

      \key a \minor
      \clef treble
      \acciaccatura { g''16 } f''1^\markup { \italic "m.s. sopra" } | 
      \acciaccatura { g''16 } f''1 | 
      f''2 e'' | 
      f''1 |

      \clef bass
      \key b \minor
      b,,8\staccato fis, b, d b, fis, d, b,, |
      \key d \major
      \tempo "Presto"
      \tuplet 6/4 4 { d,16\f( a, d fis a d') d,16( a, d fis a d') \tempo "rall." d,16( g, b, d g b) d,16( g, b, d g b) } |
      \key b \minor
      <b,,, b,,>16 d, fis, b, <b,,, b,,> d, fis, b, <b,,, b,,> d, fis, b, <b,,, b,,> d, fis, b, |
      <b,,, fis,, b,,>1 \fermata \sustainOn |
    }
  >>
  \layout { }
  \midi { }
}
