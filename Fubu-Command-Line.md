# Ideas for Later
1. 'init-pak' should be able to set up a new project
2. 'new' to create an entirely new solution & app
3. 'install-pak' should probably also allow you to use the package name for PackageFile in the uninstall mode
`some code here`




            public ColumnExpression TimeAgo()
            {
                _column.DisplayText =
                    (t, o) =>
                    {
                        var request = new GetStringRequest(_accessor, o, null)
                        {
                            Format = "{0:s}"
                        };
                        return _displayFormatter.GetDisplay(request);
                    };

                return UsingCustomFormatter("timeAgo");
            }


