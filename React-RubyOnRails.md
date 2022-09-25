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
  


