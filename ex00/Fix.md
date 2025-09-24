Pour reparer la faille il faut supprimer cette partie du code :
            var script = document.createElement("script");
            script.textContent = userInput;
            document.body.appendChild(script);

Ou creer un element qui n'est pas de type 'script'.