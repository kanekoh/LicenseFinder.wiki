Welcome to the LicenseFinder wiki!

This is the sample gemfile to use forked LicenseFinder.
Please copy blow content and write them into Gemfiles

`gem 'license_finder', :git => 'https://github.com/kanekoh/LicenseFinder', :branch => 'fixed-recursive-issue'`

And, you just execute `bundle install` or `bundle install --path vendoer/bundle`

Then, you can execute license_finder with `bundle exec license_finder`