Command for generate .po files (Example with Spanish):
`docker exec -it drscratchv3_django django-admin makemessages -l es`

Command for compile translations:
`docker exec -it drscratchv3_django django-admin compilemessages`