This page contains movies, sorted by franchise, and the settings that can be used for a reasonable HLG conversion. These settings have been determined by comparing the output of `hlgprev.sh` to monochrome SDR output of the same presentation, matching the HLG to the SDR as closely as possible.

In some cases, a movie's reference white level is specified, and this works with both 1.x and 2.x versions. In other cases, a movie may be specified twice, once for each version.

# Marvel Cinematic Universe

## Phase One

| Title                                | UPC             | Command                                    |
|--------------------------------------|-----------------|--------------------------------------------|
| _Iron Man_                           | 7-86936-86198-3 | `pq2hlg -m 826  -r 100 -s 128 pq2hlg.cube` |
| _Iron Man 2_                         | 7-86936-86201-0 | `pq2hlg -m 558  -l 1.7 -s 128 pq2hlg.cube` |
| _Thor_                               | 7-86936-86447-2 | `pq2hlg -m 566  -l 2.2 -s 128 pq2hlg.cube` |
| _Captain America: The First Avenger_ | 7-86936-86189-1 | `pq2hlg -m 595  -r 100 -s 128 pq2hlg.cube` |
| _The Avengers_                       | 7-86936-85934-8 | `pq2hlg -m 1000 -l 1.0 -s 128 pq2hlg.cube` |

## Phase Two

| Title                                 | UPC             | Command                                    |
|---------------------------------------|-----------------|--------------------------------------------|
| _Iron Man 3_                          | 7-86936-86204-1 | `pq2hlg -m 572  -r 100 -s 128 pq2hlg.cube` |
| _Thor: The Dark World_                | 7-86936-86451-9 | `pq2hlg -m 600  -l 2.6 -s 128 pq2hlg.cube` |
| _Captain America: The Winter Soldier_ | 7-86936-86192-1 | `pq2hlg -m 793  -l 1.8 -s 128 pq2hlg.cube` |
| _Avengers: Age of Ultron_             | 7-86936-85936-2 | `pq2hlg -m 1932 -l 1.6 -s 128 pq2hlg.cube` |

## Phase Three

| Title                        | UPC             | Command                                    |
|------------------------------|-----------------|--------------------------------------------|
| _Captain America: Civil War_ | 7-86936-86195-2 | `pq2hlg -m 717  -l 1.8 -s 128 pq2hlg.cube` |
| _Thor: Ragnarok_             | 7-86936-85586-9 | `pq2hlg -m 1000 -l 1.9 -s 128 pq2hlg.cube` |

# SnyderVerse

| Title                                | UPC             | Command                                    |
|--------------------------------------|-----------------|--------------------------------------------|
| _Man of Steel_                       | 8-83929-54486-8 | `pq2hlg -m 7770 -l 2.7 -s 128 pq2hlg.cube` |
|                                      |                 | `pq2hlg -m 7770 -e 1.5 -s 128 pq2hlg.cube` |
| _Batman v Superman: Dawn of Justice_ | 8-83929-53845-4 | `pq2hlg -m 4000 -r 100 -s 128 pq2hlg.cube` |
| _Wonder Woman_                       | 8-83929-55327-3 | `pq2hlg -m 1721 -l 1.4 -s 128 pq2hlg.cube` |
|                                      |                 | `pq2hlg -m 1721 -e 1.1 -s 128 pq2hlg.cube` |
| _Zack Snyder's Justice League_       | 8-83929-77473-9 | `pq2hlg -m 597  -l 2.8 -s 128 pq2hlg.cube` |
|                                      |                 | `pq2hlg -m 597  -e 1.4 -s 128 pq2hlg.cube` |

# Star Trek

| Title                                    | UPC             | Command                                     |
|------------------------------------------|-----------------|---------------------------------------------|
| _Star Trek: The Motion Picture_          | 1-91329-22750-3 | `pq2hlg -m 1000 -l 1.7  -s 128 pq2hlg.cube` |
|                                          |                 | `pq2hlg -m 1000 -e 1.2  -s 128 pq2hlg.cube` |
| _Star Trek II: The Wrath of Khan_        | 1-91329-22750-3 | `pq2hlg -m 1000 -l 1.25 -s 128 pq2hlg.cube` |
|                                          |                 | `pq2hlg -m 1000 -e 1.05 -s 128 pq2hlg.cube` |
| _Star Trek III: The Search for Spock_    | 1-91329-22750-3 | `pq2hlg -m 1000 -r 100  -s 128 pq2hlg.cube` |
| _Star Trek IV: The Voyage Home_          | 1-91329-22750-3 | `pq2hlg -m 1000 -r 100  -s 128 pq2hlg.cube` |
| _Star Trek V: The Final Frontier_        | 1-91329-22750-3 | `pq2hlg -m 1000 -l 2.5  -s 128 pq2hlg.cube` |
|                                          |                 | `pq2hlg -m 1000 -e 1.5  -s 128 pq2hlg.cube` |
| _Star Trek VI: The Undiscovered Country_ | 1-91329-22750-3 | `pq2hlg -m 1000 -r 100  -s 128 pq2hlg.cube` |
| _Star Trek: Generations_                 | 1-91329-24278-0 | `pq2hlg -m 1000 -e 1.4  -s 128 pq2hlg.cube` |
| _Star Trek: First Contact_               | 1-91329-24278-0 | `pq2hlg -m 1000 -e 1.25 -s 128 pq2hlg.cube` |

# Miscellaneous

| Title                          | UPC             | Command                                     |
|--------------------------------|-----------------|---------------------------------------------|
| _300_                          | 8-83929-71937-2 | `pq2hlg -m 439  -r 100  -s 128 pq2hlg.cube` |
| _Alita: Battle Angel_          | 0-24543-52017-7 | `pq2hlg -m 162  -r 48   -s 128 pq2hlg.cube` |
| _Ghost in the Shell_ [2017]    | 0-32429-27196-9 | `pq2hlg -m 1000 -l 2.4  -s 128 pq2hlg.cube` |
|                                |                 | `pq2hlg -m 1000 -e 1.3  -s 128 pq2hlg.cube` |
| _Interstellar_                 | 0-32429-30047-8 | `pq2hlg -m 1242 -e 0.9  -s 128 pq2hlg.cube` |
| _Rogue One: A Star Wars Story_ | 7-86936-87008-4 | `pq2hlg -m 1049 -l 1.4  -s 128 pq2hlg.cube` |
|                                |                 | `pq2hlg -m 1049 -e 1.15 -s 128 pq2hlg.cube` |
| _Titanic_ [1997]               | 1-91329-24930-7 | `pq2hlg -m 283  -e 1.05 -s 128 pq2hlg.cube` |
| _Top Gun_                      | 0-32429-33539-5 | `pq2hlg -m 1000 -e 1.2  -s 128 pq2hlg.cube` |
| _Top Gun: Maverick_            | 0-32429-34329-1 | `pq2hlg -m 617  -e 1.4  -s 128 pq2hlg.cube` |