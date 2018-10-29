# TilePipeline and TileFilter

They are components of board manager, but used for unit interaction.

Normally, board manager will find tiles using mode.

`
kitten::Event::TileList list;

	if (p_data->getString("mode") == "range")

	{

		list = m_range->getTilesInRange(p_data);

	}

	else if (p_data->getString("mode") == "all")

	{//highlight all tile

		for (int i = 0; i < m_tileList.size(); i++)

		{

			list.push_back(m_tileList[i]->getComponent<TileInfo>()->getPos());

		}

	}`

After it, you can use filter to get more accurate range.
To use filter, you must have an int value called "filter" which indicates number of filters in the ability description.
Then put name of filters you want to use in string value, from "filter0", "filter1", to the max number.
If there's no "filter", unit interaction manager will assign 0.
Below is how unit interaction manager send event. 

`
if (m_ad->m_intValue.find("filter") != m_ad->m_intValue.end())

	{

		int filterNum = m_ad->m_intValue["filter"];

		e->putInt("filter", filterNum);

		for (int i = 0; i < filterNum; i++)

		{

			std::stringstream stm;

			stm << "filter" << i;

			std::string fkey = stm.str();

			e->putString(fkey, m_ad->m_stringValue[fkey]);

		}

	}

	else

	{
		e->putInt("filter", 0);

	}`


Below is how board manager apply filter.

`
//apply filter

	int filterNum = p_data->getInt("filter");

	m_pipeline->resetFilter();

	for (int i = 0; i < filterNum; i++)

	{

		std::stringstream stm;

		stm << "filter" << i;

		std::string fkey = stm.str();

		m_pipeline->useFilter(p_data->getString(fkey));

	}

	m_pipeline->filterList(&list);`