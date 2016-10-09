lokey - a command line interface for interacting with encryption pads

lokey cache - list all available ciphers and random number generators

lokey cache cipher - list available encryption algorithms

lokey cache cipher [cipher names or UIDs] - list available encryption algorithms

lokey cache rng - list available random number generators

lokey cache rng [RNG names or UIDs] - list random number generators with matching names or UIDs

lokey help - Print help

lokey help <command> - Print help for the specified command

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] - list all pads and connections; does not use a key/password

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] connection <connection_name> - List information on specified connection

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] connection <connection_name> create <pad_size> [--chunk_size <chunk_size>] [--encrypted] [--rng <rng_uid> | --rng_name <rng_name>] - Create connection using default or specified RNG;pad size is specified in bytes; password encrypted if specified

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] connection <connection_name> encrypt <file> [--preserve_name] [--cipher <cipher_uid> | --cipher_name <cipher_name>] [--chunk_size <chunk_size>] - Encrypt file using selected cipher

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] connection <connection_name> decrypt <file> [--chunk_size <chunk_size>] - Decrypt File

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] connection <connection_name> twin <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] - Twin the connection to the target drectory

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] pad <pad_id> - List information on specified pad

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] pad <pad_id> create <pad_size> [--chunk_size <chunk_size>] [--encrypted] [--rng <rng_uid> | --rng_name <rng_name>] - Create pad using default or specified RNG;pad size is specified in bytes; password encrypted if specified

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] pad <pad_id> encrypt <file> [--preserve_name] [--cipher <cipher_uid> | --cipher_name <cipher_name>] [--chunk_size <chunk_size>] - Encrypt file using selected cipher

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] pad <pad_id> decrypt <file> [--chunk_size <chunk_size>] - Decrypt File

lokey mgmt <root_directory> [--password <password> | --query_password] [--rng_name <rng_name> | --rng <UID>] update <new_password> [--rng <rng_uid> | --rng_name <rng_name>] [--salt] - Updates the password for the pad amangement directory using the specified RNG; optionally also updates the password salt