source "https://rubygems.org"
gemspec

# Lets CI pin a dependency to one part of its allowed range, e.g. DOWN_VERSION="~> 5.0".
down_version = ENV.fetch("DOWN_VERSION", "")
gem "down", down_version unless down_version.empty?
