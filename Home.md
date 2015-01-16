conn = Faraday.new(:url => 'http://api.icndb.com') do |faraday|
  faraday.request  :url_encoded             # form-encode POST params
  faraday.response :logger                  # log requests to STDOUT
  faraday.adapter  Faraday.default_adapter  # make requests with Net::HTTP
end

## GET ##

response = conn.get '/jokes/:id'     # GET http://sushi.com/nigiri/sake.json
response


