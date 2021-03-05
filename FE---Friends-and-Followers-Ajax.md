

function follow(url){

            return $.ajax({

                url: url,

                type: 'PUT',

                contentType: "application/json",

                success: function(result) {

                    console.log(result)
                   
                }
            })
        }