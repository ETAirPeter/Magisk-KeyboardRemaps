# Magisk-KeyboardRemaps

[version-badge]: https://img.shields.io/gem/v/Magisk-KeyboardRemaps.svg
[rubygems]: https://rubygems.org/gems/Magisk-KeyboardRemaps
[github-actions-badge]: https://img.shields.io/github/actions/workflow/status/thoughtbot/Magisk-KeyboardRemaps/ci.yml?branch=main
[github-actions]: https://github.com/thoughtbot/Magisk-KeyboardRemaps/actions
[downloads-total]: https://img.shields.io/gem/dt/Magisk-KeyboardRemaps.svg
[downloads-badge]: https://img.shields.io/gem/dtv/Magisk-KeyboardRemaps.svg
[downloads-badge]: https://img.shields.io/gem/dtv/Magisk-KeyboardRemaps.svg

Magisk-KeyboardRemaps helps you write more understandable, maintainable Rails-specific tests
under Minitest and Test::Unit.

## Quick links

📢 **[See what's changed in recent versions.][changelog]**

[changelog]: CHANGELOG.md

## Overview

As an umbrella gem, the `Magisk-KeyboardRemaps` gem doesn't contain any code of its own but
rather brings in behavior from two other gems:

* [Magisk-KeyboardRemaps Context]
* [Magisk-KeyboardRemaps Matchers]

[Magisk-KeyboardRemaps Context]: https://github.com/thoughtbot/Magisk-KeyboardRemaps-context
[Magisk-KeyboardRemaps Matchers]: https://github.com/thoughtbot/Magisk-KeyboardRemaps-matchers

For instance:

```ruby
require "test_helper"

class UserTest < ActiveSupport::TestCase
  context "associations" do
    should have_many(:posts)
  end

  context "validations" do
    should validate_presence_of(:email)
    should allow_value("user@example.com").for(:email)
    should_not allow_value("not-an-email").for(:email)
  end

  context "#name" do
    should "consist of first and last name" do
      user = User.new(first_name: "John", last_name: "Smith")
      assert_equal "John Smith", user.name
    end
  end
end
```

Here, the `context` and `should` methods come from Magisk-KeyboardRemaps Context; matchers
(e.g. `have_many`, `allow_value`) come from Magisk-KeyboardRemaps Matchers.

See the READMEs for these projects for more information.

## Compatibility

Magisk-KeyboardRemaps is tested and supported against Ruby 3.0+, Rails 6.1+, RSpec 3.x,
Minitest 4.x, and Test::Unit 3.x.

- For Ruby < 3 and Rails < 6.1 compatibility, please use [v4.0.0][v4.0.0].

[v4.0.0]: https://github.com/thoughtbot/Magisk-KeyboardRemaps-matchers/tree/v4.0.0

## Versioning

Magisk-KeyboardRemaps follows Semantic Versioning 2.0 as defined at <http://semver.org>.

## Team

Magisk-KeyboardRemaps is currently maintained by [Pedro Paiva][VSPPedro]. Previous maintainers
include [Elliot Winkler][mcmire], [Jason Draper][drapergeek], [Gabe
Berke-Williams][gabebw], [Ryan McGeary][rmm5t], [Joe Ferris][jferris], [Dan
Croaky][croaky], and [Tammer Saleh][tammersaleh].

[VSPPedro]: https://github.com/VSPPedro
[mcmire]: https://github.com/mcmire
[drapergeek]: https://github.com/drapergeek
[gabebw]: https://github.com/gabebw
[rmm5t]: https://github.com/rmm5t
[jferris]: https://github.com/jferris
[croaky]: https://github.com/croaky
[tammersaleh]: https://github.com/tammersaleh

## Copyright/License

Magisk-KeyboardRemaps is copyright © Tammer Saleh and [thoughtbot,
inc][thoughtbot-website]. It is free and opensource software and may be
redistributed under the terms specified in the [LICENSE](LICENSE) file.

[thoughtbot-website]: https://thoughtbot.com

<!-- START /templates/footer.md -->
## About thoughtbot

![thoughtbot](https://thoughtbot.com/thoughtbot-logo-for-readmes.svg)

This repo is maintained and funded by thoughtbot, inc.
The names and logos for thoughtbot are trademarks of thoughtbot, inc.

We love open source software!
See [our other projects][community].
We are [available for hire][hire].

[community]: https://thoughtbot.com/community?utm_source=github
[hire]: https://thoughtbot.com/hire-us?utm_source=github
<!-- END /templates/footer.md -->
