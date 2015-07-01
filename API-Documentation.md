

Create Snippet

    API NAME : Create Snippet
    INPUT : snippet_text ,private
    Sample INPUT FORMAT: {"snippet": {"snippet_text": "gkumar@enbake.com" ,"private": true}}
    API URL :http://localhost:3000/snippets
    METHOD : POST
    SAMPLE CURL REQUEST : curl -v http://localhost:3000/snippets -X POST -H "Accept: application/json" -H "Content-Type: application/json" -d '{"snippet": {"snippet_text": "sample snippets text" ,"private": true}}'

creating new sub admin

    API NAME : List recent n snippets 
    INPUT : count
    Sample INPUT FORMAT: '{"count":1}'
    API URL :http://localhost:3000/recent_snippets
    METHOD : GET
    SAMPLE CURL REQUEST : curl -i -H "Accept: application/json" -H "Content-type: application/json" -X GET -d '{"count":1}' http://localhost:3000/recent_snippet
