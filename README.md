<h1 align="center">
  <a href="https://ydah.github.io/bezier_curver/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  bezier_curver
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/bezier_curver"><img src="https://img.shields.io/gem/v/bezier_curver?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="bezier_curver.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2"></a>
  <a href="https://github.com/ydah/bezier_curver/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/bezier_curver/test.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/bezier_curver/">Website</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

Interactive Bezier curve drawing tool using Ruby2D.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'bezier_curver'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install bezier_curver
```

Ruby2D 1.x uses SDL3. If the installer reports that the native extension was not built, run `ruby2d setup` (or `bundle exec ruby2d setup` with Bundler).

## Usage

Run the tool from command line:

```bash
bezier_curver
```

Or use it in your Ruby code:

```ruby
BezierCurver.run
```

## Controls

- Left Click: Add control point
- ESC: Clear all points
- Curves are automatically drawn every 5 control points

## Development

After checking out the repo, run `bundle install` to install dependencies. Then, run `bundle exec rake` to run tests.

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/ydah/bezier_curver.

## License

The gem is available as open source under the terms of the MIT License.
