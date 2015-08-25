## Versioning

* [Semantic Versioning](http://semver.org/)
* [pessimize](https://github.com/joonty/pessimize), [blog](http://joncairns.com/2013/07/using-the-pessimistic-version-constraint-operator-with-ruby-gem-versions/)

## Ruby

| Metric Type        | About           | Name  | Plugin |
| ------------- |-------------| -----| -----|
| cyclic complexity | -- | [metric_fu-Saikuro](https://github.com/metricfu/Saikuro), [saikuro-treemap](https://github.com/metricfu/saikuro_treemap) | metric_fu |
| code style | -- | [rails_best_practices](https://github.com/railsbp/rails_best_practices) | metric_fu |
| test coverage | -- | [rcov](http://rubygems.org/gems/rcov), [SimpleCov](https://github.com/colszowka/simplecov), [SimpleCov-rcov-text](https://github.com/kina/simplecov-rcov-text) | metric_fu |
| opinionated Object Oriented Design Inferometer | -- | [metric_fu-roodi](https://github.com/metricfu/roodi), [roodi](https://github.com/roodi/roodi) | metric_fu |
| duplicate / similar code | -- | [flay](https://github.com/seattlerb/flay) | metric_fu |
| code churn | -- | [Churn](http://github.com/danmayer/churn) |  metric_fu |
| complexity | -- | [flog](https://github.com/seattlerb/flog) | metric_fu |
| code smells | -- | [reek](https://github.com/troessner/reek) | metric_fu |
| abc complexity, style | -- | [cane](http://github.com/square/cane) | metric_fu |
| lines of code/test | -- | [code_metrics](https://github.com/bf4/code_metrics) | metric_fu |
| git pre-commit hook | checks commit style and content | [overcommit](https://github.com/causes/overcommit) | -- |
| mutation testing | -- | [mutant](https://github.com/mbj/mutant) | in consideration |
| complexity vs. churn | -- | [turbulence](https://github.com/chad/turbulence) | in consideration |
| static analysis, security scanner | -- | [brakeman](https://github.com/metricfu/brakeman) | -- |
| CI build enforcer | coverage, documentation, etc. | [Fudge](https://github.com/Sage/fudge) | -- |
| static analysis meta tool | code review with support for reek, rubocop,flay, brakeman, rails_best_practices, jshint, spell, git commit analyzer  | [Pronto](https://github.com/mmozuras/pronto) | -- |
| static analysis meta tool | reek, flay flog, [can be like a private code climate](https://github.com/whitesmith/rubycritic/wiki/Building-your-own-Code-Climate) | [RubyCritic](https://github.com/whitesmith/rubycritic) | -- |
| multi-tool static analysis | rubocop, cane, reek, flog and flay | [quality](https://github.com/apiology/quality) |  -- |
| static analysis, TODO comments | code climate engine | [codeclimate-fixme](https://github.com/codeclimate/codeclimate-fixme) | -- |
| multi-tool static analysis | -- | reek, rubocop | [ruby-appraiser](https://github.com/simplymeasured/ruby-appraiser) | -- |
| code relationships | social graph of Ruby objects | [society](https://github.com/CoralineAda/society) | --
| checks gemfile for known vulnerabilities | -- | [holepicker](https://github.com/jsuder/holepicker) | -- |
| predictive bug finder | mines git history | [bugspots](https://github.com/igrigorik/bugspots) | in consideration |
| static analysis | magic number detector | [mago](https://github.com/greyblake/mago) | -- |
| -- | - -| [Outlaw](https://github.com/bglusman/Outlaw) | -- |
| -- | -- | [perftools.rb](https://github.com/tmm1/perftools.rb) | -- |
| meta ci metric gem tools | -- | [devtools](https://github.com/rom-rb/devtools) | -- |
| sandi meter | [sandi metz rules](http://robots.thoughtbot.com/post/50655960596/sandi-metz-rules-for-developers) | [sandi_meter](https://github.com/makaroni4/sandi_meter) | -- |
| static analysis | extracts code notes | [code_notes](https://github.com/bf4/code_notes/) | -- |
| static analysis | latent object detector | [latent object detector](https://github.com/kerrizor/latent_object_detector) | -- |
| static analysis | -- | [Excellent](https://github.com/simplabs/excellent) | -- |
| -- | -- | [appraisal](https://github.com/thoughtbot/appraisal) | -- |
| static analysis, linter, code style | -- | [RuboCop](https://github.com/bbatsov/rubocop) | -- |
| static analysis, code style | -- | [tailor](https://github.com/turboladen/tailor) | -- |
| schema/code analyzer | rails only | [lol_dba](https://github.com/plentz/lol_dba) | -- |
| checks rails app for missing db indices  | -- | [consistency fail](https://github.com/trptcolin/consistency_fail) | -- |
| static analysis, linter | -- | [ruby-lint](https://github.com/YorickPeterse/ruby-lint/) | -- |
| static analysis | -- | [pelusa](https://github.com/codegram/pelusa), rbx only | -- |
| static analysis | cyclic complexity | [fukuzatsu](https://gitlab.com/coraline/fukuzatsu) | -- |
| -- | -- | [Git statistics](https://github.com/kevinjalbert/git_statistics) | -- |
| git statistics | -- | [Git Pissed](https://github.com/chrishunt/git-pissed) | -- |
| static analysis | -- | [laser](https://github.com/metricfu/laser) | -- |
| -- | -- | [discover unused partials](https://github.com/vinibaggio/discover-unused-partials) | -- |
| mutation tester | -- | [heckle](https://github.com/metricfu/heckle) | -- |
| -- | -- | [gauntlet](https://github.com/metricfu/gauntlet) | -- |
| git/ruby stats | -- | [repo depot](https://github.com/metricfu/repodepot-ruby), [video RailsConf 2010](https://www.youtube.com/watch?v=L9ccnRixyMg) | -- |
| -- | -- | [rails indexes](https://github.com/eladmeidar/rails_indexes) | -- |
| -- | -- | [hopper](https://github.com/holman/hopper) | -- |
| -- | -- | [metriks](https://github.com/eric/metriks) | -- |
| -- | -- | [autometric](https://rubyforge.org/projects/autometric) [video](http://blip.tv/ben-burkert/autometric-demo-478616) | -- |
| dead code detector | -- | [old_yeller](https://github.com/schleyfox/old_yeller) | -- |
| code metrics, non-ruby | -- | [PMD](https://github.com/pmd/pmd) | -- |
| mutation testing | Haskell's QuickCheck in ruby | [rushcheck](https://github.com/IKEGAMIDaisuke/rushcheck) | -- |
| cyclomatic complexity | requires rcov, rspec | [crap4r](https://github.com/kevinrutherford/crap4r/blob/master/bin/crap4r) | -- |
| duplicate lines report | from simian | [dont_repeat_yourself](https://github.com/21croissants/dont_repeat_yourself) | -- |
| static analysis | determine if safe to eval | [rufus-treechecker](https://github.com/jmettraux/rufus-treechecker) | -- |
| static analysis | finds duplicate code | [towelie](https://github.com/gilesbowkett/towelie) | -- |

* [jenkins ruby metrics](https://github.com/jenkinsci/rubymetrics-plugin) also [1](https://github.com/fabn/rails-jenkins-template), [2](http://artsy.github.io/blog/2012/10/09/how-to-run-rspec-test-suites-in-parallel-with-jenkins-ci-build-flow/), [3](http://www.multunus.com/2011/07/continuous-delivery-code-metrics-with-metrical), [4](https://wiki.jenkins-ci.org/display/JENKINS/Configuring+a+Rails+build), [5](https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java), [6](http://reefpoints.dockyard.com/ruby/2012/03/05/our-ci-setup.html), [7](http://danmcclain.net/blog/2011/11/22/using-jenkins-with-rails/), [8](http://www.natontesting.com/2011/01/12/rspec-and-ci_reporter/), [9](http://www.natontesting.com/2012/05/25/rspec-junit-formatter-for-jenkins/)
* [code_rippa doc printer](https://github.com/benjamintanweihao/code_rippa)
* [language agnostic code metrics, python](https://github.com/matsu911/code_metrics), [ruby](https://github.com/alexeypetrushin/code_stats)
* [test smells](http://jakescruggs.blogspot.com/2009/04/smells-of-testing-signs-your-tests-are.html)
* misc rails code stats [0](https://github.com/rails/rails/pull/11148), [1](https://github.com/nathanhumbert/rails_code_stats/tree/master/lib), [2](https://github.com/danmayer/code_statistics), [3](https://github.com/joshbuddy/code_stats/blob/master/lib/code_stats.rb)
* git stats [1](https://rubygems.org/gems/gitstats), [2](https://rubygems.org/gems/gitstats-ruby), [3](https://github.com/tomgi/git_stats)

## Debugging

* [valgrind and gdb](http://blog.flavorjon.es/2009/06/easily-valgrind-gdb-your-ruby-c.html)
* [PLine](https://github.com/soba1104/PLine)
* [RbLineProf](https://github.com/tmm1/rblineprof)

## How to use metrics / tools