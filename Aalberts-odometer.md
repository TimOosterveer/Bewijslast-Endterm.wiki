## Knelpunt Codepen 

In eerste instantie heb ik geprobeerd deze animatie werkend te krijgen in een codepen met css, ik kwam hier echter niet uit en ben ik daarom opzoek gegaan naar een alternatief voor deze animatie. De knelpunten waar ik tegen aanliep tijdens het maken van deze animatie zijn, met alleen css is dit niet mogelijk, de cijfers moeten oplopen (onder naar boven) en meerdere cijfers moeten naast elkaar animeren. 

Hier is de [codepen](https://codepen.io/DikkeTimo/pen/JjVrNXL) link

## Oplossingsrichting

Tijdens mijn research kwam ik erachter dat deze animatie redelijk vaak wordt gebruikt op websites en dat deze allemaal odometer gebruiken om dit effect te bereiken.

Dit is de oplossingsrichting voor de animatie die niet mogelijk is met plain css, ik heb hiervoor een package gebruikt [odometer](https://www.npmjs.com/package/react-odometerjs). 

```js
import React, { FC, ReactElement } from 'react';

import { BackgroundImageWorld, CounterLocation } from '../../components';
import { LocationMap } from '../../entities/LocationMap/LocationMap';
import trans from '../../helpers/trans';
import { calculateTotal } from './helpers';

import './LocationMapContainer.scss';

interface LocationMapContainerProps {
    locationsValue?: LocationMap;
    className?: string;
}

const LocationMapContainer: FC<LocationMapContainerProps> = ({ locationsValue, className = '' }): ReactElement => {
    const totalLocationValue = calculateTotal(locationsValue);

    if (!locationsValue) {
        return (
            <div className={`location-map-container ${className}`}>
                <BackgroundImageWorld className="location-map-container__image" />
            </div>
        );
    }

    return (
        <div className={`location-map-container ${className}`}>
            <BackgroundImageWorld
                className="location-map-container__image"
            />

            <CounterLocation
                animationDelay={1}
                locationName={trans('containers.locationMapContainer.northAmerica')}
                locationNumber={locationsValue.america}
                className="location-map-container__north-america"
            />

            <CounterLocation
                animationDelay={2}
                locationName={trans('containers.locationMapContainer.westernEurope')}
                locationNumber={locationsValue.westernEurope}
                className="location-map-container__western-europe"
            />

            <CounterLocation
                animationDelay={3}
                locationName={trans('containers.locationMapContainer.easternEurope')}
                locationNumber={locationsValue.easternEuropeRussia}
                className="location-map-container__eastern-europe"
            />

            <CounterLocation
                animationDelay={4}
                locationName={trans('containers.locationMapContainer.asiaPacific')}
                locationNumber={locationsValue.apacMiddleEastAfrica}
                className="location-map-container__asia-pacific"
            />

            <div className="location-map-container__total-number-wrapper">
                <CounterLocation
                    animationDelay={1}
                    locationName={trans('containers.locationMapContainer.locationsWorldWide')}
                    locationNumber={totalLocationValue}
                    className="location-map-container__total-number"
                    titleClassName="location-map-container__total-number-title"
                />
            </div>
        </div>
    );
};

export default LocationMapContainer;

```

```js
import React, {
    FC,
    ReactElement,
    useEffect,
    useState,
} from 'react';

import Odometer from 'react-odometerjs';

import './CounterLocation.scss';

interface CounterLocationProps {
    locationNumber: number;
    locationName?: string;
    animationDelay: number;
    className?: string;
    titleClassName?: string;
}

const CounterLocation: FC<CounterLocationProps> = ({
    locationNumber,
    locationName,
    animationDelay,
    className = '',
    titleClassName = '',
}): ReactElement => {
    const [odoMeterValue, setOdoMeterValue] = useState(0);

    useEffect((): () => void => {
        const timeoutId = setTimeout(() => setOdoMeterValue(locationNumber), animationDelay * 1000);

        return () => {
            clearTimeout(timeoutId);
        };
    }, []);

    return (
        <div className={`container-location ${className}`}>
            <Odometer
                value={odoMeterValue}
                format="dd"
                className="container-location__counter"
            />

            <h5 className={`container-location__title ${titleClassName}`}>
                {locationName}
            </h5>
        </div>
    );
};

export default CounterLocation;

```
## Valideren

Hier valideer ik de animatie bij een ux designer die deze animatie inzichtelijk heeft gemaakt in het design.

<img width="900" alt="Scherm­afbeelding 2024-06-05 om 09 21 54" src="https://github.com/TimOosterveer/Bewijslast-Endterm/assets/62908209/f81acdcd-a082-44c6-a4bf-e9c53b0a7983">
