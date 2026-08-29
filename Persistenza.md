Per la relazione/Wiki è un esempio molto pulito di DIP + OCP senza complicare inutilmente il progetto

SAX avrebbe più senso con XML molto grandi perché legge il documento sequenzialmente senza caricarlo interamente in memoria, per un salvataggio di poche decine di righe sarebbe solamente più complicato, DOM scelta migliore per il nostro progetto che contiene file relativamente piccoli