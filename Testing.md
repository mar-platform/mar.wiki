
End-to-end testing MAR is complex because there are several external dependencies, in particular:

* Crawlers and analysers
* The inverted index backed by HBase
* The REST API

It would be very hard to provide mocks for all of these components, so the proposed solution is as follows:

* Test files are considered `external-resources`. That is, we don't use real data for testing, but a set of dedicated test files available at http://mar-search.org/external-resources. Make sure that you have run `bin/test/sync-resources.sh` to obtain the files and place them in the proper folder.
* A script that takes these files and simulates a crawler, analysis and index process so that there is a clean system with the test data. Run `bin/test/mock-crawler.sh` to execute this process.
* Before executing the test cases HBase must be running. Run `bin/test/run-docker.sh` to have an HBase test instance running. To kill when you finish run `bin/test/kill-docker.sh`. 

If you want to run all tests at once, the script `bin/test/test-all.sh` is in charge of running docker, executing the test cases and then killing docker at the end.