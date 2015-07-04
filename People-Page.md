## Editing the People Page:

If adding a person with a role category not listed on the site already, you must add the role to the roles section of the _config.yml file adding both a key and the display name as in this example of creating the alumni role: 

` - {key: alum, name: Alumni}`

After adding the role to the config file or if the role already exists, you must add the person to the people.yml file, which is located within the _data directory, by supplying the display name, bio, role, and webpage if applicable.