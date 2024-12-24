# Flowchart


```mermaid
---
title: Ecxod\\Symlink\\symlink()
config:
  markdownAutoWrap: false
---

%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"nodeTextAlign": "left"}}}%%
flowchart TB
    direction TB
    A@{ shape: lean-l, label: "namespace Ecxod\\Symlink" }
    B["`use function Ecxod\Funktionen{logg}`"]
    A ~~~ B
    B ~~~ protectedArrays 
    protectedArrays ~~~ protectedStrings
    protectedStrings --> CONSTRUCT

    protectedArrays[-Array: $chartjs<BR>-Array: $dist<BR>-Array: $font<BR>-Array: $icons<BR>
                    -Array: $jquery<BR>-Array: $prismjs<BR>-Array: $popperjs<BR>-Array: $mathjax<BR>-Array: $tinymce]
    protectedStrings[-string: $workspace<BR>-string: $documentroot<BR>-string: $doxygenfolder<BR>
                     -string: $staticfolder<BR>-string: $staticfolder_bs<BR>-string: $popperfolder]

    subgraph CONSTRUCT ["_constructor()"]
        direction TB

        CONST@{ shape: diamond, label: "SERVER_ADDR" }
        CONST -- BLACK IP --> DOC1
        CONST -- in_arr(IP, SERVER_ARR) --> DOC1
        CONST -- else --> ERR1([Err: UNDOCUMENTED IP])
        DOC1([documentroot])
        DOC1 -- empty --> ERR2([Err: UNDOCUMENTED ROOT])
        DOC1 --> DOC2([workspace]) --> MKDIR


        subgraph MKDIR["create folder"]
            direction TB

            %% hier erzeugen wir einen Baum von Ordner, der notwendig ist um Weitere Links zu setzen.

            FUNC1 -- Yes --> FUNC2
            FUNC1{is_dir<br>**doxygenfolder**} -- No --> DOC3([mkdir -p **doxygenfolder**]) --> FUNC2

            FUNC2 -- Yes --> DOC5
            FUNC2{is_dir<br>**staticfolder**} -- No --> DOC4([mkdir -p **staticfolder**]) --> DOC5([staticfolder_bs]) --> FUNC10

            FUNC10{is_dir<br>**@popperjs**} -- No --> FUNC20([mkdir -p **@popperjs**]) -->  FUNC11
            FUNC10 -- Yes --> FUNC11

            %% Enthält folgende Links : dist(link), font(link), icons(link)
            FUNC11{is_dir<br>**bs**} -- No --> FUNC21([mkdir -p **bs**]) -->  FUNC12
            FUNC11 -- Yes --> FUNC12

            %% css ist ein Ordner (hier werden die /scss rein minimisiert)
            FUNC12{is_dir<br>**css**} -- No --> FUNC22([mkdir -p **css**]) -->  FUNC13
            FUNC12 -- Yes --> FUNC13

            %% phcss ist ein Ordner für css scripte im Format php
            FUNC13{is_dir<br>**phcss**} -- No --> FUNC23([mkdir -p **phcss**]) -->  FUNC14
            FUNC13 -- Yes --> FUNC14

            %% Ordner für Javascript inklusive jquery(link)
            FUNC14{is_dir<br>**js**} -- No --> FUNC24([mkdir -p **js**]) -->  FUNC15
            FUNC14 -- Yes --> FUNC15

            %% Ordner für Bilder
            FUNC15{is_dir<br>**img**} -- No --> FUNC25([mkdir -p **img**]) -->  RETURN1@{label: 'create label'}
            FUNC15 -- Yes --> RETURN1
       end

        MKDIR --> MKLABEL

        subgraph MKLABEL["create label"]
            direction TB
            %% Unicode-Zeichen „➔“ (U+2794)
            FUNC30{**installed?<br>bootstrap**} -- No --> FUNC40@{label: '$this➔dist'} --> FUNC31
            FUNC30 -- Yes --> FUNC31
            FUNC31{**installed?<br>bootstrap-icons**} -- No --> FUNC41a@{label: '$this➔font'} --> FUNC41b@{label: '$this➔icons'} -->  FUNC32
            FUNC31 -- Yes --> FUNC32
            FUNC32{**installed?<br>jquery**} -- No --> FUNC42@{label: '$this➔jquery'} --> FUNC52@{label: '$this➔jquery'} --> FUNC33
            FUNC32 -- Yes --> FUNC33
            FUNC33{**installed?<br>prismjs**} -- No --> FUNC43@{label: '$this➔prismjs'} --> FUNC34
            FUNC33 -- Yes --> FUNC34
            FUNC34{**installed?<br>mathjax**} -- No --> FUNC44@{label: '$this➔mathjax'} --> FUNC35
            FUNC34 -- Yes --> FUNC35
            FUNC35{**installed?<br>popperjs**} -- No --> FUNC45@{label: '$this➔popperjs'} --> FUNC36
            FUNC35 -- Yes --> FUNC36
            FUNC36{**installed?<br>tinymce**} -- No --> FUNC46@{label: '$this➔tinymce'} --> FUNC37
            FUNC36 -- Yes --> FUNC37
            FUNC37{**installed?<br>tinymce**} -- No --> FUNC47@{label: '$this➔tinymce'} --> RETURN2@{label: 'create links'}
            FUNC37 -- Yes --> RETURN2
       end 

       MKLABEL --> LINKER 

       subgraph LINKER ["create links"]
           direction TB
           LINKER2@{label: 'function: create_symlink()'}

           LINKER2 --> chk54{"$this➔jquery"} -- No --> LN4@{label: 'create_symlink:<br>$this➔jquery'} --> chk51
                       chk54 -- Yes --> chk51
           
           %% bootstrap
                       chk51{"$this➔dist"} -- No --> LN1@{label: 'create_symlink:<br>$this➔dist'} --> chk52
                       chk51 -- Yes --> chk52

           %% bootstrap-icons
                       chk52{"$this➔font"} -- No --> LN2@{label: 'create_symlink:<br>$this➔font'} --> chk53 
                       chk52 -- Yes --> chk53 
                       chk53{"$this➔icons"} -- No --> LN3@{label: 'create_symlink:<br>$this➔icons'} --> RETURN3@{label: 'return'}
                       chk53 -- Yes --> RETURN3

       end

       LINKER --> RETURN10@{label: 'return'}







    end


















```