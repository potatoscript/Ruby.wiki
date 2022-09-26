- Create React application with Ruby on Rails run `rails new appName --webpack=react --database=postgresql -T`
- `rails db:create`
- Next create models
  - `rails g model Airline name image_url slug`
  - `rails g model Review title description score:integer airline:belongs_to ` 
     the belongs_to will establish the relationship between the Review with the Airline model
     - open up the `review.rb` will see the belongs_to :airline was created for you
  - `rails db:migrate`
  - we need to set the relationship in the `airline.rb` model manually
    ```ruby
      class Airline < ApplicationRecord
         has_many :reviews
   
         before_create :slugify

         def slugify
            self.slug = name.parameterize #this was to convert the param like 'United Airlines' into 'united-airlines'
         end

         def avg_score
            reviews.average(:score).round(2).to_f #round to decimal 2 and convert into float
         end
      end 
    ```
- Edit the `seeds.rb` in the db
```ruby
airlines = Airline.create([
 {
   name: "United Airlines", 
   image_url: "https://open-flights.s3.amazonaws.com/United-Airlines.png"
 },
 {
   name: "Southwest", 
   image_url: "https://open-flights.s3.amazonaws.com/Southwest-Airlines.png"
 },
 {
   name: "Delta", 
   image_url: "https://open-flights.s3.amazonaws.com/Delta.png"
 },
 {
  name: "Alaska Airlines",
  image_url: "https://open-flights.s3.amazonaws.com/Alaska-Airlines.png"
 },
 {
   name: "JetBlue",
   image_url: "https://open-flights.s3.amazonaws.com/JetBlue.png"
 },
 {
   name: "American Airlines",
   image_url: "https://open-flights.s3.amazonaws.com/American-Airlines.png"
 }
])

reviews = Review.create([
 {
   title: 'Great airline',
   description: 'I had a lovely time.',
   score: 5,
   airline: airlines.first
  },
  {
   title: 'Bad airline',
   description: 'I had a bad time.',
   score: 1,
   airline: airlines.first
  }
])
```
  - run the `seed data` `rails db:seed`
  - now you go to the console `rails c` and try type `Airline.first` `Airline.count` `Review.count`
  `airline = Airline.first` follow by `airline.reviews`
  - next check the avg method working or not via typing `airline.avg_score`

- Create API
  - go to browser and type `fast json api` and look for `github.com/Netflix/fast_jsonapi`
  - insert this `gem 'fast_jsonapi'` into our `Gemfile`
  - run `bundle install`
  - create airline serializer type `rails g serializer Airline name image_url slug`
  - create review serializer type `rails g serializer Review title description score airline_id`
     - `Serialization converts an object in memory into a stream of bytes that can be recreated when needed. Serializers in Ruby on Rails convert a given object into a JSON format. Serializers control the particular attributes rendered when an object or model is converted into a JSON format.`
  - go to `airline_serializer.rb` and add `has_many :reviews` 
  - now we can test the serializer in the console by typing 
    - `AirlineSerializer.new(airline)`
    - AirlineSerializer.new(airline).serialized_json
    - AirlineSerializer.new(airline).as_json
  
  - Setup Routes for the apps
    - go to routes.rb and add namespace
      ```ruby
         root "pages#home"
         namespace ;api do
           namespace :v1 do
              resources :airlines, param: :slug
              resources :reviews, only: [:create, :destroy]
           end
         end
         get '*path', to: 'pages#home', via :all  #this is to let us using the react router to handle the it
      ```
  - create controllers
    >controllers>api>v1>airlines_controller.rb
    ```ruby
       module Api
          module V1
            class AirlinesController < ApplicationController
               # get all the data from the database and render the data using our serializer
               def index
                  airlines = Airline.all
                  # and pass to our serializer

                  render json: AirlineSerializer.new(airlines, options).serialized_json    
               end

               def show
                 airline = Airline.find_by(slug: params[:slug])

                 render json: AirlineSerializer.new(airline, options).serialized_json   
               end

               def create
                 airline = Airline.new(airline_params)
                
                 if airline.save
                    render json: AirlineSerializer.new(airline).serialized_json 
                 else
                    render json: { error: airline.error.messages }, status: 422
                 end
               end
  
               def update
                 airline = Airline.find_by(slug: params[:slug])
                
                 if airline.update(airline_params)
                    render json: AirlineSerializer.new(airline, options).serialized_json 
                 else
                    render json: { error: airline.error.messages }, status: 422
                 end
               end

               def destroy
                 airline = Airline.find_by(slug: params[:slug])
                
                 if airline.destroy
                    head :no_content
                 else
                    render json: { error: airline.error.messages }, status: 422
                 end
               end
  
               private

               def airline_params
                 params.require(:airline).permit(:name, :image_url)
               end
               
               def options
                 @options ||= { include: %i[reviews]}
               end

            end
          end
       end        
    ```
    >controllers>api>v1>reviews_controller.rb
    ```ruby
       module Api
          module V1
            class ReviewsController < ApplicationController

               def create
                 review = Review.new(review_params)

                 if review.save
                    render json: RevieｗSerializer.new(review).serialized_json             
                 else
                    render json: { error: review.errors.messages }, status: 422
                 end
               end

               def destroy
                 review = Review.find(params[:id])

                 if review.destroy
                    head :no_content        
                 else
                    render json: { error: review.errors.messages }, status: 422
                 end
               end

               private
 
               def review_params
                 params.require(:review).permit(:title, :description, :score, :airline_id)
               end

            end
          end
       end        
    ```
- Test the API in the postman
   `GET http://localhost:3000/api/v1/airlines.json`






