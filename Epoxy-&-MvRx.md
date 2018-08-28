[Epoxy](https://github.com/airbnb/epoxy) is an open source library by Airbnb that makes it easier to build complex  layouts. It builds on top of RecyclerView, and allows you to work with multiple view types in a declarative, reactive way.

### Epoxy's Philosophy
Epoxy uses immutable "models" to describe the interface between data and view. An `EpoxyModel` class exists for each unique view in your layout, and defines how the view is created, styled, and bound to data. Epoxy provides a powerful annotation processor to generate these models for you based on custom views or databinding layouts.

To create the layout of a page, EpoxyModels are declared in the order that views should appear, and which data to bind to them. This is called "building models". Since the models are immutable they must be rebuilt whenever the data changes to provide a new snapshot that describes the view.

This looks like this (adopted from the MvRx sample app):
```
fun buildModels() {
  marquee {
    id("marquee")
    title("Dad Jokes")
  }

  state.jokes.forEach { joke ->
    basicRow {
        id(joke.id)
        title(joke.joke)
        clickListener { _ ->
            navigateTo(
                R.id.action_dadJokeIndex_to_dadJokeDetailFragment,
                DadJokeDetailArgs(joke.id)
            )
        }
    }
  }

  loadingRow {
    onBind { _, _, _ -> viewModel.fetchNextPage() }
  }
}

### MvRx & Epoxy
This creates a 



