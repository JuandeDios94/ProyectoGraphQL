consulta uno
#1. personaje por id: 
query consult1 {
character (id: 45) {
 id
 name
  status
  species
}
}
respuesta:
{
  "data": {
    "character": {
    "id": "45",
    "name": "Bill",
    "status": "Alive",
    "species": "Human"
    }
  }
}

