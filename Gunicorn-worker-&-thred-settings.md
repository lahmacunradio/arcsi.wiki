### In code

https://github.com/lahmacunradio/arcsi/blob/master/entrypoint.sh

### Background links

- "Official" Gunicorn documentation: https://docs.gunicorn.org/en/stable/design.html
- Good from the community: https://stackoverflow.com/questions/38425620/gunicorn-workers-and-threads and also https://dev.to/lsena/gunicorn-worker-types-how-to-choose-the-right-one-4n2c
- Related know-how on Python's global interpreter (also referred to on the previous link): https://realpython.com/python-gil/
- More comments in one our previous PRs: https://github.com/lahmacunradio/arcsi/blob/master/entrypoint.sh

### Further links
- On parallelism for the same route: https://stackoverflow.com/questions/35051499/how-to-get-flask-gunicorn-to-handle-concurrent-requests-for-the-same-route/
