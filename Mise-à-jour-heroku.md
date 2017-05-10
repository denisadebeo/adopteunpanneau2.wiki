
# deployement
rake routes RAILS_ENV=production

rake db:migrate RAILS_ENV= production

rake assets:precompile RAILS_ENV= production

git push heroku master
