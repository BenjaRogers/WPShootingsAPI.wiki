This is a python code snippet that will return all ~7500 records in the database. Load this into your choice python environment, pip install requests and you should be good to go. 
   

    import json
    base_url = 'https://wpshootingsapi.herokuapp.com/' 
    def get_token():
        response = requests.get(base_url+'login', auth=(<username>, <password>))
        return json.loads(response.content)['token']


    def get_content():
        headers = \
            {
                'Accept': '*/*',
                'Content-Type': 'application/json',
                'x-access-token': get_token()
            }
        response = requests.get(base_url+'person', headers=headers)
        return json.loads(response.content)
    print(get_content())

