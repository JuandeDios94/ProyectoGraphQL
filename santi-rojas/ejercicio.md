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
respuesta 1:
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

consulta dos
query consult2  {
characters (page: 2) {
info {
count
pages
}
 results {
 id
 name
}
}
}
 resultado 2: 

{
  "data": {
    "characters": {
      "info": {
        "count": 826,
        "pages": 42
      },
      "results": [
        {
          "id": "21",
          "name": "Aqua Morty"
        },
        {
          "id": "22",
          "name": "Aqua Rick"
        },
        {
          "id": "23",
          "name": "Arcade Alien"
        },
        {
          "id": "24",
          "name": "Armagheadon"
        },
        {
          "id": "25",
          "name": "Armothy"
        },
        {
          "id": "26",
          "name": "Arthricia"
        },
        {
          "id": "27",
          "name": "Artist Morty"
        },
        {
          "id": "28",
          "name": "Attila Starwar"
        },
        {
          "id": "29",
          "name": "Baby Legs"
        },
        {
          "id": "30",
          "name": "Baby Poopybutthole"
        },
        {
          "id": "31",
          "name": "Baby Wizard"
        },
        {
          "id": "32",
          "name": "Bearded Lady"
        },
        {
          "id": "33",
          "name": "Beebo"
        },
        {
          "id": "34",
          "name": "Benjamin"
        },
        {
          "id": "35",
          "name": "Bepisian"
        },
        {
          "id": "36",
          "name": "Beta-Seven"
        },
        {
          "id": "37",
          "name": "Beth Sanchez"
        },
        {
          "id": "38",
          "name": "Beth Smith"
        },
        {
          "id": "39",
          "name": "Beth Smith"
        },
        {
          "id": "40",
          "name": "Beth's Mytholog"
        }
      ]
    }
  }
}

//3. query consult3  {
location(id: 2) {
id
name
type
dimension
}
}

respuesta 3:
{
  "data": {
    "location": {
      "id": "2",
      "name": "Abadango",
      "type": "Cluster",
      "dimension": "unknown"
    }
  }
}

//4. query consult4  {
characters{
results {
id
name
status
}
}
}

respuesta 4:
{
  "data": {
    "characters": {
      "results": [
        {
          "id": "1",
          "name": "Rick Sanchez",
          "status": "Alive"
        },
        {
          "id": "2",
          "name": "Morty Smith",
          "status": "Alive"
        },
        {
          "id": "3",
          "name": "Summer Smith",
          "status": "Alive"
        },
        {
          "id": "4",
          "name": "Beth Smith",
          "status": "Alive"
        },
        {
          "id": "5",
          "name": "Jerry Smith",
          "status": "Alive"
        },
        {
          "id": "6",
          "name": "Abadango Cluster Princess",
          "status": "Alive"
        },
        {
          "id": "7",
          "name": "Abradolf Lincler",
          "status": "unknown"
        },
        {
          "id": "8",
          "name": "Adjudicator Rick",
          "status": "Dead"
        },
        {
          "id": "9",
          "name": "Agency Director",
          "status": "Dead"
        },
        {
          "id": "10",
          "name": "Alan Rails",
          "status": "Dead"
        },
        {
          "id": "11",
          "name": "Albert Einstein",
          "status": "Dead"
        },
        {
          "id": "12",
          "name": "Alexander",
          "status": "Dead"
        },
        {
          "id": "13",
          "name": "Alien Googah",
          "status": "unknown"
        },
        {
          "id": "14",
          "name": "Alien Morty",
          "status": "unknown"
        },
        {
          "id": "15",
          "name": "Alien Rick",
          "status": "unknown"
        },
        {
          "id": "16",
          "name": "Amish Cyborg",
          "status": "Dead"
        },
        {
          "id": "17",
          "name": "Annie",
          "status": "Alive"
        },
        {
          "id": "18",
          "name": "Antenna Morty",
          "status": "Alive"
        },
        {
          "id": "19",
          "name": "Antenna Rick",
          "status": "unknown"
        },
        {
          "id": "20",
          "name": "Ants in my Eyes Johnson",
          "status": "unknown"
        }
      ]
    }
  }
}

